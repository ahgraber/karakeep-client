# Delta for Bookmark Operations

## ADDED Requirements

### Requirement: Read bookmark content in chunks

The client SHALL provide a `get_bookmark_content` method that returns one chunk of a bookmark's readable content as a `BookmarkReadableContent`.
The method SHALL accept an optional format (`markdown` or `text`), an optional maximum chunk size in characters, and an optional continuation cursor.
If the maximum chunk size is less than 1 or greater than 50000, the method SHALL raise `ValueError` and SHALL NOT send a request.
If the server responds with an HTTP error status, the method SHALL raise `APIError`.

Serves: write-python-against-karakeep

#### Scenario: First chunk

- **GIVEN** the client is authenticated and a bookmark ID is known
- **WHEN** `get_bookmark_content(bookmark_id)` is called
- **THEN** a `BookmarkReadableContent` is returned with the chunk text, its character range, and `next_cursor`

#### Scenario: Last chunk

- **GIVEN** a previous chunk returned a non-null `next_cursor`
- **WHEN** `get_bookmark_content(bookmark_id, cursor=next_cursor)` returns the final chunk
- **THEN** `next_cursor` is `None` and `truncated` is false

#### Scenario: Chunk size at the range limits

- **GIVEN** a caller passes a maximum chunk size of 1 or 50000
- **WHEN** `get_bookmark_content()` is called
- **THEN** the request is sent with that size

#### Scenario: Chunk size out of range

- **GIVEN** a caller passes a maximum chunk size of 0, -1, or 50001
- **WHEN** `get_bookmark_content()` is called
- **THEN** a `ValueError` is raised and no request is sent

#### Scenario: Server rejects the request

- **GIVEN** the server responds with HTTP 400 (malformed cursor), 404 (bookmark or endpoint not found), or 409 (content changed after the cursor was issued)
- **WHEN** `get_bookmark_content()` is called
- **THEN** an `APIError` that names the status code is raised

**Schema reference:** karakeep-api.json `GET /bookmarks/{bookmarkId}/content` — query params `format`, `maxChars`, `cursor`; response `BookmarkReadableContent`

## MODIFIED Requirements

### Requirement: Search bookmarks by query

> Previously: the method had no search-mode option.

The client SHALL provide a method to search bookmarks by a required query string, with optional sort order, page size, cursor, content inclusion, and search mode (`fts`, `semantic`, or `hybrid`).
When the caller does not set a search mode, the request SHALL NOT include a `searchMode` parameter.

Serves: write-python-against-karakeep

#### Scenario: Search returns matching bookmarks

- **GIVEN** the client is authenticated
- **WHEN** `search_bookmarks(q)` is called with a query string
- **THEN** a `PaginatedBookmarks` object is returned containing matching bookmarks

**Schema reference:** karakeep-api.json `GET /bookmarks/search` — query params `q`, `sortOrder`, `limit`, `cursor`, `includeContent`, `searchMode`; response `PaginatedBookmarks`

#### Scenario: Search page size limit enforced

- **GIVEN** a caller requests search results with `limit` greater than 100
- **WHEN** `search_bookmarks()` is called
- **THEN** a `ValueError` is raised before any API request is made

#### Scenario: Search mode not set

- **GIVEN** a caller does not pass a search mode
- **WHEN** `search_bookmarks(q)` is called
- **THEN** the request contains no `searchMode` parameter

#### Scenario: Search mode set

- **GIVEN** a caller passes `search_mode="hybrid"`
- **WHEN** `search_bookmarks(q, search_mode="hybrid")` is called
- **THEN** the request contains `searchMode=hybrid`
