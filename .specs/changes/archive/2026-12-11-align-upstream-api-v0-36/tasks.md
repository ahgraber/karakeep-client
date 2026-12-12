# Tasks: Align with Upstream API v0.36

The implementation was written before this proposal.
Checked tasks record work that exists in the working tree; unchecked tasks close evidence gaps.

## Schema Snapshot

- [x] Replace `.specs/schemas/karakeep-api.json` with the upstream spec at v0.36.0, and set `generated` to 2026-12-11 in `.specs/schemas/.schema-sources.yaml`

## Data Models

- [x] Add optional `embedding_status` and `first_created_at` to `Bookmark` and `BookmarkUpdateResponse`
- [x] Add optional `preferred_preview`, `reader_view_score` (0 to 100), and `reader_view_status` to `ContentTypeLink`
- [x] Add optional `size` to `BookmarkAsset`
- [x] Add optional `prefix` and `suffix` to `Highlight`
- [x] Add `HighlightBookmarkRef` and `HighlightWithBookmark(Highlight)`, and change `PaginatedHighlights.highlights` to `list[HighlightWithBookmark]`
- [x] Add `ReadableContentRange` and `BookmarkReadableContent`
- [x] Test "Bookmark from the oldest supported server": `TestUpstreamAdditiveFields.test_bookmark_without_new_fields_defaults_to_none`
- [x] Test "Bookmark from the current server": `TestUpstreamAdditiveFields.test_bookmark_with_new_fields_parses_values`
- [x] Test "Highlight listing item without upstream additions": add `TestHighlightContext.test_paginated_highlights_item_without_upstream_additions_defaults_to_none`, with a payload that has no `prefix`, `suffix`, or `bookmark`; it replaces the narrower `test_paginated_highlights_items_without_bookmark_validate`
- [x] Test "Reader-view score out of range": `TestUpstreamAdditiveFields.test_content_link_reader_view_score_out_of_range_raises`
- [x] Test "Reader-view score at the range limits": add `TestUpstreamAdditiveFields.test_content_link_reader_view_score_at_limits_accepted`, parametrized over 0 and 100
- [x] Test "Highlight context fields": `TestHighlightContext.test_highlight_prefix_suffix_parsed`
- [x] Test "Listing item with a bookmark summary": change `TestHighlightContext.test_highlight_with_bookmark_parses_bookmark_ref` to validate through `PaginatedHighlights` and assert `isinstance(item, Highlight)`
- [x] Test "Chunk with more content" and "Last chunk" (model): `TestBookmarkReadableContent.test_readable_content_valid_payload_parses`
- [x] Test "Required field missing": `TestBookmarkReadableContent.test_readable_content_missing_required_field_raises`
- [x] Test "PATCH response validates without content or tags": `TestBookmarkUpdateResponse.test_optional_fields_populated`
- [x] Test "PATCH response from the oldest supported server": rename `TestBookmarkUpdateResponse.test_required_fields_only` to `test_oldest_server_fields_only_defaults_to_none`, and assert that `source`, `embedding_status`, and `first_created_at` are `None`

## Bookmark Operations

- [x] Add a `search_mode` argument to `search_bookmarks`, sent as `searchMode`
- [x] Add `get_bookmark_content` for `GET /bookmarks/{bookmarkId}/content`, with the `max_chars` range check
- [x] Test "Search returns matching bookmarks": `test_search_bookmarks_success`
- [x] Test "Search page size limit enforced": `test_search_bookmarks_limit_validation`
- [x] Test "Search mode not set": `test_search_bookmarks_default_mode_omits_search_mode_from_request`
- [x] Test "Search mode set": `test_search_bookmarks_with_all_parameters`
- [x] Test "First chunk": `TestGetBookmarkContent.test_get_bookmark_content_defaults_returns_chunk`
- [x] Test "Last chunk": `TestGetBookmarkContent.test_get_bookmark_content_last_chunk_has_no_cursor`
- [x] Test "Chunk size at the range limits": `TestGetBookmarkContent.test_get_bookmark_content_max_chars_boundaries_accepted`
- [x] Test "Chunk size out of range": `TestGetBookmarkContent.test_get_bookmark_content_max_chars_out_of_range_raises`
- [x] Test "Server rejects the request": `TestGetBookmarkContent.test_get_bookmark_content_http_error_raises_api_error`

## Documentation

- [x] Document in the `search_bookmarks` docstring that servers older than v0.33.1 ignore `search_mode`
- [x] Document in the `get_bookmark_content` docstring the 400, 404, and 409 causes
- [x] Add `get_bookmark_content` and the search modes to the README operations list
