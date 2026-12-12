# Proposal: Align with Upstream API v0.36

## Intent

The upstream Karakeep API changed between the March 2026 schema snapshot and Karakeep v0.36.0.
The client still works, but it drops new response fields without notice, it cannot use semantic search, and it has no access to the readable-content endpoint.
The `Highlight` and `PaginatedHighlights` models also no longer match the upstream shape.
The baseline specs do not state which server versions the client supports, so each new field raises the same compatibility question again.

## User Stories

### Story: write-python-against-karakeep

As a Python developer, I want a client library that matches the Karakeep API of the server I run, so that I can write Python code against Karakeep without hand-written HTTP calls.

## Scope

**In scope:**

- data-models: optional `embeddingStatus` and `firstCreatedAt` on `Bookmark` and `BookmarkUpdateResponse`
- data-models: optional `preferredPreview`, `readerViewScore`, and `readerViewStatus` on `ContentTypeLink`
- data-models: optional `size` on `BookmarkAsset`
- data-models: optional `prefix` and `suffix` on `Highlight`; a `HighlightWithBookmark` item type in `PaginatedHighlights`
- data-models: a `BookmarkReadableContent` model
- data-models: a stated minimum server version (v0.32.0), and a reworded PATCH-response scenario that describes the fields every supported server returns
- bookmark-operations: a `search_mode` argument on `search_bookmarks`
- bookmark-operations: a `get_bookmark_content` method for `GET /bookmarks/{bookmarkId}/content`
- A refreshed upstream schema snapshot in `.specs/schemas/karakeep-api.json`

**Out of scope:**

- Feed endpoints, `GET /assets/{assetId}/signed-url`, and `POST /problem-reports`
- Client methods that return highlights
- Client-side checks of the upstream length limits on `note` (50,000 characters) and `text` (100,000 characters)
- Client-side checks that semantic and hybrid search use relevance sorting only
- `datetime` types for date fields; they stay `str`
- Changes to endpoints the client does not call (backups, admin, `GET /tags`)

## Approach

Add each new response field as optional with a `None` default, because a v0.32.0 server does not send it.
Keep the existing `Literal` value sets for enum-like fields, and use the same pattern for the new enum-like fields.
Model `HighlightWithBookmark` as a subclass of `Highlight`, so code that checks `isinstance(item, Highlight)` keeps working.

Send `searchMode` only when the caller sets it, so a request without it is unchanged for every server.
A v0.32.0 server ignores `searchMode` and returns full-text results; the client documents this and does not detect it.

`get_bookmark_content` returns one chunk per call; the caller passes `next_cursor` back to read the next chunk.
The client checks `max_chars` against the upstream range (1 to 50,000) before it sends the request.
HTTP errors (400, 404, 409) reach the caller as `APIError`; a v0.32.0 server returns 404 because it has no such route.

The implementation exists in the working tree; it was written before this proposal.
The tasks record that work and add the evidence that each requirement needs.

## Resolved Questions

- 2026-12-11 Product north star: the two-sentence version in `NORTH-STAR.md`, without a compatibility commitment.
  Decided with the user.
- 2026-12-11 Oldest supported server: Karakeep v0.32.0.
  Responses from v0.32.0 and later must validate.
  Decided with the user.
- 2026-12-11 New endpoints: add the readable-content endpoint only; leave feeds, signed URLs, and problem reports out.
  Decided with the user.
- 2026-12-11 Highlight models: fix them to match upstream, although no client method returns highlights yet.
  Decided with the user.
- 2026-12-11 Search sort compatibility: do not document or test the server's response to a non-relevance sort with semantic or hybrid mode.
  Decided with the user.
