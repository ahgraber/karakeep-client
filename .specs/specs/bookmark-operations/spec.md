# Bookmark Operations Specification

> Generated from code analysis on 2026-03-29
> Source files: src/karakeep_client/karakeep.py, src/karakeep_client/models.py

## Purpose

Define the client's bookmark CRUD operations, paginated listing, search, and URL-based lookup against the Karakeep API.
All operations are asynchronous and return validated Pydantic models.

## Requirements

### Requirement: Retrieve paginated bookmarks

The client SHALL provide a method to retrieve a single page of bookmarks with optional filters for archived status, favourited status, sort order, page size, cursor, and content inclusion.

#### Scenario: Fetch one page of bookmarks

- **GIVEN** the client is authenticated and connected
- **WHEN** `get_bookmarks_paged()` is called with optional filter parameters
- **THEN** a `PaginatedBookmarks` object is returned containing bookmarks and an optional next cursor

**Schema reference:** karakeep-api.json `GET /bookmarks` — query params `archived`, `favourited`, `sortOrder`, `limit`, `cursor`, `includeContent`; response `PaginatedBookmarks`

#### Scenario: Page size limit enforced

- **GIVEN** a caller requests bookmarks with `limit` greater than 100
- **WHEN** `get_bookmarks_paged()` is called
- **THEN** a `ValueError` is raised before any API request is made

### Requirement: Retrieve a single bookmark by ID

The client SHALL provide a method to retrieve a single bookmark by its ID, with optional content inclusion control.

#### Scenario: Fetch bookmark by ID

- **GIVEN** the client is authenticated and a valid bookmark ID is known
- **WHEN** `get_bookmark(bookmark_id)` is called
- **THEN** a `Bookmark` object is returned

**Schema reference:** karakeep-api.json `GET /bookmarks/{bookmarkId}` — path param `bookmarkId`; response `Bookmark`

### Requirement: Read bookmark content in chunks

The client SHALL provide a `get_bookmark_content` method that returns one chunk of a bookmark's readable content as a `BookmarkReadableContent`.
The method SHALL accept an optional format (`markdown` or `text`), an optional maximum chunk size in characters, and an optional continuation cursor.
If the maximum chunk size is less than 1 or greater than 50000, the method SHALL raise `ValueError` and SHALL NOT send a request.
If the server responds with an HTTP error status, the method SHALL raise `APIError`.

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

### Requirement: Search bookmarks by query

The client SHALL provide a method to search bookmarks by a required query string, with optional sort order, page size, cursor, content inclusion, and search mode (`fts`, `semantic`, or `hybrid`).
When the caller does not set a search mode, the request SHALL NOT include a `searchMode` parameter.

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

### Requirement: Look up bookmark ID by URL

The client SHALL provide a method to find a bookmark's ID by its URL, performing URL normalization to match bookmarks that differ only by trailing slash or scheme normalization.
Search results whose extracted URL is not a valid URL SHALL be skipped rather than aborting the lookup.

#### Scenario: URL match found

- **GIVEN** a bookmark exists with a URL that normalizes to the same value as the input
- **WHEN** `get_bookmark_id_by_url(url)` is called
- **THEN** the matching bookmark's ID is returned

#### Scenario: No URL match found

- **GIVEN** no bookmark exists matching the normalized input URL
- **WHEN** `get_bookmark_id_by_url(url)` is called
- **THEN** `None` is returned

#### Scenario: Empty or blank URL

- **GIVEN** the input URL is empty or whitespace-only
- **WHEN** `get_bookmark_id_by_url(url)` is called
- **THEN** `None` is returned without making an API request

#### Scenario: Text bookmark with non-URL source_url is skipped

- **GIVEN** search results include a text bookmark whose `source_url` is not a valid URL, followed by a link bookmark whose URL matches the lookup target
- **WHEN** `get_bookmark_id_by_url(url)` is called
- **THEN** the text bookmark is skipped silently and the matching link bookmark's ID is returned

#### Scenario: All candidates have non-URL source_url

- **GIVEN** all search results have non-URL or absent extractable URLs
- **WHEN** `get_bookmark_id_by_url(url)` is called
- **THEN** `None` is returned

### Requirement: Create bookmarks by type

The client SHALL provide a method to create bookmarks of type `link`, `text`, or `asset`, validating that type-specific required fields are present before making the API call.

#### Scenario: Create link bookmark

- **GIVEN** `bookmark_type` is `"link"` and `url` is provided
- **WHEN** `create_bookmark()` is called
- **THEN** a `Bookmark` object representing the created bookmark is returned

**Schema reference:** karakeep-api.json `POST /bookmarks` — request body discriminated by `type` (`link`, `text`, `asset`); response `Bookmark`

#### Scenario: Create link bookmark without URL

- **GIVEN** `bookmark_type` is `"link"` and `url` is not provided
- **WHEN** `create_bookmark()` is called
- **THEN** a `ValueError` is raised

#### Scenario: Create text bookmark without text

- **GIVEN** `bookmark_type` is `"text"` and `text` is not provided
- **WHEN** `create_bookmark()` is called
- **THEN** a `ValueError` is raised

#### Scenario: Create asset bookmark without required fields

- **GIVEN** `bookmark_type` is `"asset"` and `asset_type` or `asset_id` is missing
- **WHEN** `create_bookmark()` is called
- **THEN** a `ValueError` is raised

### Requirement: Delete a bookmark by ID

The client SHALL provide a method to delete a bookmark by its ID, returning `None` on success.

#### Scenario: Successful deletion

- **GIVEN** a valid bookmark ID
- **WHEN** `delete_bookmark(bookmark_id)` is called
- **THEN** `None` is returned

**Schema reference:** karakeep-api.json `DELETE /bookmarks/{bookmarkId}` — 204 No Content

### Requirement: Update a bookmark by ID

The client SHALL provide a method to partially update a bookmark by its ID, returning a `BookmarkUpdateResponse` reflecting the metadata fields present in the PATCH response.
Tags, content, and assets are not included in the PATCH response.

#### Scenario: Successful update returns partial response model

- **GIVEN** a valid bookmark ID and non-empty update data
- **WHEN** `update_bookmark(bookmark_id, update_data)` is called
- **THEN** a `BookmarkUpdateResponse` is returned containing the updated metadata fields

**Schema reference:** karakeep-api.json `PATCH /bookmarks/{bookmarkId}` — partial update request body; response partial bookmark (metadata only, no `tags`/`content`/`assets`)

#### Scenario: Empty update data

- **GIVEN** an empty `update_data` dictionary
- **WHEN** `update_bookmark()` is called
- **THEN** a `ValueError` is raised

## Technical Notes

- **Implementation**: `src/karakeep_client/karakeep.py` — `get_bookmarks_paged`, `get_bookmark`, `search_bookmarks`, `get_bookmark_id_by_url`, `create_bookmark`, `delete_bookmark`, `update_bookmark`
- **Dependencies**: client-lifecycle, data-models, url-validation
