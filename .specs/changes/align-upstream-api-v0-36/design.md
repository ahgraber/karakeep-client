# Design: Align with Upstream API v0.36

## Context

The client is a thin async wrapper around the Karakeep REST API.
It validates every response into a Pydantic model before it returns.
`KarakeepBaseModel` does not set `extra`, so Pydantic ignores response fields that a model does not declare.

This change follows the upstream schema at Karakeep v0.36.0 (snapshot in `.specs/schemas/karakeep-api.json`, fetched 2026-12-11).
The oldest supported server is v0.32.0 (proposal, Resolved Questions).

These facts about older servers come from the upstream source at tag `v0.32.0`:

- The `GET /bookmarks/search` route validates its query with `z.object(...)` and passes only `q`, `cursor`, `limit`, and `includeContent` to the search.
  Zod 4 removes unknown keys from a `z.object` without an error, so a v0.32.0 server ignores `searchMode` and returns full-text results.
- The bookmark router has no `/:bookmarkId/content` route, so a v0.32.0 server returns 404 for the readable-content endpoint.
- `searchMode` and the readable-content endpoint first ship in v0.33.1.
  There is no v0.33.0 tag.
- Bookmark embeddings (`embeddingStatus`) were added upstream on 2026-05-31, after v0.32.0 (2026-05-08).

## Decisions

### Decision: New response fields are optional

**Chosen:** Declare each field that upstream added after v0.32.0 as optional, with a `None` default, even where the v0.36.0 schema marks it required.

**Rationale:** A v0.32.0 server does not send these fields.
A required field would make every response from that server fail validation, which breaks the supported-server requirement.

**Alternatives considered:**

- Required fields that match the v0.36.0 schema: catch upstream regressions, but reject every response from v0.32.0 to v0.35.
- Leave the fields undeclared: no validation failures, but callers get no typed access, which the user story asks for.

### Decision: New enum-like fields use fixed value sets

**Chosen:** Type `embeddingStatus`, `preferredPreview`, `readerViewStatus`, `bookmarkType`, and `format` as `Literal` value sets, with `None` for the optional fields.

**Rationale:** This matches the existing models and the baseline requirement "Enforce literal type constraints on enum-like fields".
Callers get exhaustive values for type checking.

**Alternatives considered:**

- Plain `str`: tolerates new upstream values, but breaks the existing convention and gives callers no value set.

### Decision: HighlightWithBookmark subclasses Highlight

**Chosen:** `HighlightWithBookmark(Highlight)` adds one optional `bookmark` attribute of type `HighlightBookmarkRef`.

**Rationale:** The upstream `HighlightWithBookmark` schema is the `Highlight` schema plus `bookmark`.
A subclass keeps `isinstance(item, Highlight)` true for listing items, which the "Represent highlight listings" requirement promises.

**Alternatives considered:**

- A separate model that holds a `Highlight`: callers would need `item.highlight.text` instead of `item.text`, and `isinstance` checks would fail.

### Decision: Rename the minimal PATCH-response scenario

**Chosen:** Replace the baseline scenario "PATCH response with only required fields" with "PATCH response from the oldest supported server", marked with `modified-removes`.

**Rationale:** The old name and text said "required fields", and a reader could take that for the upstream contract.
The v0.36.0 schema requires `embeddingStatus`, which that list does not contain.
The new text describes the fields that every supported server returns, which is what the scenario tests.

**Alternatives considered:**

- Keep the name and edit only the body: the name would still say "required fields".

### Decision: Send searchMode only when the caller sets it

**Chosen:** `search_bookmarks` adds `searchMode` to the query only when `search_mode` is not `None`.
The client does not detect whether the server honored the mode.

**Rationale:** A request without `searchMode` is the same request that every supported server already handles.
Detection would need a server-version check or a second request, and no story asks for it.

**Alternatives considered:**

- Always send `searchMode=fts` by default: harmless on v0.32.0 (ignored), but it changes every request for no gain.
- Query the server version and raise if the mode is unsupported: extra request and an extra failure mode, with no endpoint for this in the client today.

### Decision: get_bookmark_content returns one chunk per call

**Chosen:** One method call returns one chunk.
The caller loops on `next_cursor`.
The client checks `max_chars` against 1 to 50,000 before it sends the request.
The format argument is named `content_format`, because `format` shadows a Python built-in; it maps to the `format` query parameter.

**Rationale:** This matches the endpoint's shape and the other paged methods (`get_bookmarks_paged`, `search_bookmarks`), which also return one page per call.
The range check gives a `ValueError` without a round trip, like the existing `limit` checks.

**Alternatives considered:**

- An async iterator that reads every chunk: convenient, but no story asks for it, and the caller loses control of the 409 case (content changed during reading).

## Architecture

```text
search_bookmarks(q, ..., search_mode)
  └─► _call("GET", "bookmarks/search", params={..., "searchMode": search_mode})
        └─► _call drops None params ─► searchMode sent only when set

get_bookmark_content(bookmark_id, content_format, max_chars, cursor)
  ├─► max_chars outside 1..50000 ─► ValueError (no request)
  └─► _call("GET", "bookmarks/{id}/content", params={format, maxChars, cursor})
        ├─► 2xx ─► BookmarkReadableContent.model_validate
        └─► 400 / 404 / 409 ─► _make_request raises APIError("HTTP {status} ...")

Bookmark / BookmarkUpdateResponse / ContentTypeLink / BookmarkAsset / Highlight
  └─► new fields: Optional[...] = None  (absent on v0.32.0 servers)

PaginatedHighlights.highlights: list[HighlightWithBookmark]
  └─► HighlightWithBookmark(Highlight) + bookmark: HighlightBookmarkRef | None
```

## Risks

- **Older servers ignore `searchMode`**: a caller who asks for semantic search on v0.32.0 gets full-text results with no error.
  Mitigation: the `search_bookmarks` docstring states that servers older than v0.33.1 ignore the parameter.
- **New upstream enum values**: if upstream adds a value to a `Literal` field, for example a fifth `readerViewStatus`, every response that carries it fails validation.
  Mitigation: the next schema refresh detects the new value; widen the value set in that change.
- **Ambiguous 404 from the content endpoint**: a missing bookmark and a server without the endpoint both return 404.
  Mitigation: the `get_bookmark_content` docstring names both causes.
