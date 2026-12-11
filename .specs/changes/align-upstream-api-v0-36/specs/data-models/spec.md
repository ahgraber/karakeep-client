# Delta for Data Models

## ADDED Requirements

### Requirement: Accept responses from supported servers

The models SHALL validate every response that a Karakeep server at v0.32.0 or later returns for an endpoint the client calls.
A response field that a v0.32.0 server does not return SHALL be optional, and its attribute SHALL be `None` when the field is absent.

Serves: write-python-against-karakeep

#### Scenario: Bookmark from the oldest supported server

- **GIVEN** a bookmark payload from a v0.32.0 server, without `embeddingStatus`, `firstCreatedAt`, `preferredPreview`, `readerViewScore`, `readerViewStatus`, or asset `size`
- **WHEN** the payload is validated as `Bookmark`
- **THEN** validation succeeds, and `embedding_status`, `first_created_at`, `content.preferred_preview`, `content.reader_view_score`, `content.reader_view_status`, and each asset's `size` are `None`

#### Scenario: Bookmark from the current server

- **GIVEN** a bookmark payload from a v0.36.0 server that includes all of those fields
- **WHEN** the payload is validated as `Bookmark`
- **THEN** validation succeeds, and each attribute holds the value from the payload

#### Scenario: Highlight listing item without upstream additions

- **GIVEN** a highlight listing item without `prefix`, `suffix`, or `bookmark`
- **WHEN** the listing is validated as `PaginatedHighlights`
- **THEN** validation succeeds, and `prefix`, `suffix`, and `bookmark` are `None`

### Requirement: Expose upstream bookmark and highlight fields

The models SHALL expose these response fields as snake_case attributes:

- `embeddingStatus` and `firstCreatedAt` on `Bookmark` and `BookmarkUpdateResponse`.
- `preferredPreview`, `readerViewScore`, and `readerViewStatus` on link content.
- `size` on `BookmarkAsset`.
- `prefix` and `suffix` on `Highlight`.

`readerViewScore` SHALL be an integer from 0 to 100, and a value outside that range SHALL fail validation.

Serves: write-python-against-karakeep

#### Scenario: Reader-view score at the range limits

- **GIVEN** link content with `readerViewScore` equal to 0 or 100
- **WHEN** the content is validated
- **THEN** `reader_view_score` holds that value

#### Scenario: Reader-view score out of range

- **GIVEN** link content with `readerViewScore` equal to -1 or 101
- **WHEN** the content is validated
- **THEN** a `ValidationError` is raised

#### Scenario: Highlight context fields

- **GIVEN** a highlight payload with `prefix` and `suffix` strings
- **WHEN** the payload is validated as `Highlight`
- **THEN** `prefix` and `suffix` hold those strings

### Requirement: Represent highlight listings

Each item in `PaginatedHighlights.highlights` SHALL be a `HighlightWithBookmark`.
A `HighlightWithBookmark` SHALL be an instance of `Highlight`, and SHALL expose an optional `bookmark` attribute with nullable `title` and `url`.

Serves: write-python-against-karakeep

#### Scenario: Listing item with a bookmark summary

- **GIVEN** a highlight listing item with `bookmark` set to `{"title": "Example", "url": null}`
- **WHEN** the listing is validated as `PaginatedHighlights`
- **THEN** the item is an instance of `Highlight`, `bookmark.title` is `"Example"`, and `bookmark.url` is `None`

### Requirement: Represent readable bookmark content

The system SHALL provide a `BookmarkReadableContent` model for one chunk of readable bookmark content.
The model SHALL require `bookmarkId`, `bookmarkType`, `format`, `content`, `contentVersion`, `range` (with `start`, `end`, and `total`), `nextCursor`, and `truncated`.
`nextCursor` SHALL accept null, and its attribute SHALL be `None` for the last chunk.

Serves: write-python-against-karakeep

#### Scenario: Chunk with more content

- **GIVEN** a payload with `nextCursor` set to a string and `truncated` set to true
- **WHEN** the payload is validated as `BookmarkReadableContent`
- **THEN** `next_cursor` holds the string, and `range.start`, `range.end`, and `range.total` hold the payload values

#### Scenario: Last chunk

- **GIVEN** a payload with `nextCursor` set to null and `truncated` set to false
- **WHEN** the payload is validated as `BookmarkReadableContent`
- **THEN** `next_cursor` is `None`

#### Scenario: Required field missing

- **GIVEN** a payload without one of `contentVersion`, `range`, `nextCursor`, or `truncated`
- **WHEN** the payload is validated as `BookmarkReadableContent`
- **THEN** a `ValidationError` is raised

## MODIFIED Requirements

### Requirement: Represent PATCH bookmark partial response

> Previously: the minimal-payload scenario called its field list "the required fields", which a reader could take for the upstream contract.

The system SHALL provide a `BookmarkUpdateResponse` model matching the partial object returned by `PATCH /bookmarks/{bookmarkId}`, which includes metadata fields only and does not include `tags`, `content`, or `assets`.

Serves: write-python-against-karakeep

#### Scenario: PATCH response validates without content or tags

- **GIVEN** a PATCH response payload containing `id`, `createdAt`, `modifiedAt`, `archived`, `favourited`, `taggingStatus`, `summarizationStatus`, and `userId` but no `tags`, `content`, or `assets` fields
- **WHEN** the payload is validated as `BookmarkUpdateResponse`
- **THEN** the model is populated successfully with all present fields

<!-- modified-removes: PATCH response with only required fields -->

#### Scenario: PATCH response from the oldest supported server

- **GIVEN** a PATCH response with only the fields that every supported server returns: `id`, `createdAt`, `modifiedAt`, `archived`, `favourited`, `taggingStatus`, `summarizationStatus`, `userId`
- **WHEN** the payload is validated as `BookmarkUpdateResponse`
- **THEN** the other fields (`title`, `note`, `summary`, `source`, `embedding_status`, `first_created_at`) default to `None`
