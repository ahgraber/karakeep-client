# Data Models Specification

> Generated from code analysis on 2026-03-29
> Source files: src/karakeep_client/models.py

## Purpose

Define the Pydantic data models that represent Karakeep API payloads.
All models support both camelCase (API wire format) and snake_case (Python convention) field access, with discriminated content types for bookmark payloads.

## Requirements

### Requirement: Support camelCase and snake_case field access

All Karakeep data models SHALL accept both camelCase (API alias) and snake_case (Python name) input, and serialize to camelCase by default.

#### Scenario: Parse camelCase API response

- **GIVEN** a JSON payload with camelCase field names from the Karakeep API
- **WHEN** the payload is validated by a Karakeep model
- **THEN** fields are accessible via snake_case attribute names

#### Scenario: Serialize to camelCase for API requests

- **GIVEN** a populated model instance
- **WHEN** `model_dump(by_alias=True)` is called
- **THEN** the output dictionary uses camelCase keys matching the API wire format

#### Scenario: Snake_case output available on demand

- **GIVEN** a populated model instance
- **WHEN** `model_dump(by_alias=False)` is called
- **THEN** the output dictionary uses snake_case keys

### Requirement: Discriminate bookmark content types

The `Bookmark` model SHALL accept content payloads of type `link`, `text`, `asset`, or `unknown`, automatically selecting the correct content model based on the `type` field.

#### Scenario: Link content parsed correctly

- **GIVEN** a bookmark payload with `content.type` equal to `"link"`
- **WHEN** the bookmark is validated
- **THEN** the `content` field is an instance of the link content model with URL and metadata fields

#### Scenario: Asset content parsed correctly

- **GIVEN** a bookmark payload with `content.type` equal to `"asset"`
- **WHEN** the bookmark is validated
- **THEN** the `content` field is an instance of the asset content model with asset type and asset ID

#### Scenario: Unknown content type accepted

- **GIVEN** a bookmark payload with `content.type` equal to `"unknown"`
- **WHEN** the bookmark is validated
- **THEN** the `content` field is an instance of the unknown content model

### Requirement: Support cursor-based pagination models

The system SHALL provide paginated response models with a list of items and an optional next cursor for sequential page retrieval.

#### Scenario: Paginated bookmarks with next page

- **GIVEN** a paginated API response with a non-null `nextCursor`
- **WHEN** the response is validated as `PaginatedBookmarks`
- **THEN** the `next_cursor` field contains the cursor for the next page

#### Scenario: Paginated bookmarks at last page

- **GIVEN** a paginated API response with a null `nextCursor`
- **WHEN** the response is validated as `PaginatedBookmarks`
- **THEN** the `next_cursor` field is `None`

### Requirement: Enforce literal type constraints on enum-like fields

Models SHALL enforce literal type constraints on fields such as `attached_by`, `asset_type`, `color`, `source`, `tagging_status`, and `type`, rejecting invalid values at validation time.

#### Scenario: Valid literal value accepted

- **GIVEN** a payload with a `taggingStatus` value of `"success"`
- **WHEN** the model is validated
- **THEN** the field is set to `"success"`

#### Scenario: Invalid literal value rejected

- **GIVEN** a payload with an `assetType` value not in the allowed set
- **WHEN** the model is validated
- **THEN** a `ValidationError` is raised

### Requirement: Represent PATCH bookmark partial response

The system SHALL provide a `BookmarkUpdateResponse` model matching the partial object returned by `PATCH /bookmarks/{bookmarkId}`, which includes metadata fields only and does not include `tags`, `content`, or `assets`.

#### Scenario: PATCH response validates without content or tags

- **GIVEN** a PATCH response payload containing `id`, `createdAt`, `modifiedAt`, `archived`, `favourited`, `taggingStatus`, `summarizationStatus`, and `userId` but no `tags`, `content`, or `assets` fields
- **WHEN** the payload is validated as `BookmarkUpdateResponse`
- **THEN** the model is populated successfully with all present fields

#### Scenario: PATCH response from the oldest supported server

- **GIVEN** a PATCH response with only the fields that every supported server returns: `id`, `createdAt`, `modifiedAt`, `archived`, `favourited`, `taggingStatus`, `summarizationStatus`, `userId`
- **WHEN** the payload is validated as `BookmarkUpdateResponse`
- **THEN** the other fields (`title`, `note`, `summary`, `source`, `embedding_status`, `first_created_at`) default to `None`

### Requirement: Represent tag attach response

The system SHALL provide a `BookmarkTagsAttachResponse` model with an `attached` field containing the list of tag IDs that were attached.

#### Scenario: Attach response validates

- **GIVEN** a response payload `{"attached": ["id1", "id2"]}`
- **WHEN** the payload is validated as `BookmarkTagsAttachResponse`
- **THEN** the `attached` field contains the list of tag ID strings

### Requirement: Represent tag detach response

The system SHALL provide a `BookmarkTagsDetachResponse` model with a `detached` field containing the list of tag IDs that were detached.

#### Scenario: Detach response validates

- **GIVEN** a response payload `{"detached": ["id1"]}`
- **WHEN** the payload is validated as `BookmarkTagsDetachResponse`
- **THEN** the `detached` field contains the list of tag ID strings

### Requirement: Accept responses from supported servers

The models SHALL validate every response that a Karakeep server at v0.32.0 or later returns for an endpoint the client calls.
A response field that a v0.32.0 server does not return SHALL be optional, and its attribute SHALL be `None` when the field is absent.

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

#### Scenario: Listing item with a bookmark summary

- **GIVEN** a highlight listing item with `bookmark` set to `{"title": "Example", "url": null}`
- **WHEN** the listing is validated as `PaginatedHighlights`
- **THEN** the item is an instance of `Highlight`, `bookmark.title` is `"Example"`, and `bookmark.url` is `None`

### Requirement: Represent readable bookmark content

The system SHALL provide a `BookmarkReadableContent` model for one chunk of readable bookmark content.
The model SHALL require `bookmarkId`, `bookmarkType`, `format`, `content`, `contentVersion`, `range` (with `start`, `end`, and `total`), `nextCursor`, and `truncated`.
`nextCursor` SHALL accept null, and its attribute SHALL be `None` for the last chunk.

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

## Technical Notes

- **Implementation**: `src/karakeep_client/models.py` — `KarakeepBaseModel`, `Bookmark`, `BookmarkUpdateResponse`, `BookmarkTagsAttachResponse`, `BookmarkTagsDetachResponse`, `PaginatedBookmarks`, `ContentTypeLink`, `ContentTypeText`, `ContentTypeAsset`, `ContentTypeUnknown`, `BookmarkAsset`, `Asset`, `Tag`, `TagShort`, `Highlight`, `PaginatedHighlights`, `BookmarkList`
- **Dependencies**: none
- **Schema reference**: karakeep-api.json `components/schemas` — `Bookmark`, `PaginatedBookmarks`, `Tag`, `Highlight`, `BookmarkList`, `Asset`, content type discriminated union via `type` field
