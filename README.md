# karakeep_client

A small, focused Python client for a subset of the Karakeep API (<https://docs.karakeep.app/>).

This package provides an async client to interact with Karakeep programmatically, including bookmarking, asset uploads, tagging, and simple search/pagination helpers.

## Features

- Async KarakeepClient built on httpx2
- Get, search, create, update and delete bookmarks
- Upload and retrieve assets
- Attach/detach assets and tags from bookmarks
- Optional Pydantic response validation (models are provided)
- Utility to collect all bookmark URLs

### Quick overview of supported operations

- get_bookmarks_paged: fetch a single page of bookmarks (supports pagination via cursor)
- get_bookmark: fetch a specific bookmark by id
- get_bookmark_content: read a bookmark's content as markdown or text, one chunk at a time (cursor-based)
- search_bookmarks: search bookmarks with query, pagination, sorting, and full-text, semantic, or hybrid mode
- create_bookmark / update_bookmark / delete_bookmark
- upload_new_asset / get_asset
- add_bookmark_tags / delete_bookmark_tags
- attach_bookmark_asset / update_bookmark_asset / delete_bookmark_asset
- get_all_urls: convenience function to collect all bookmark URLs

## Installation

From GitHub with `uv` (no PyPI publish required):

For projects using `pyproject.toml`:

```bash
uv add "karakeep-client @ git+https://github.com/ahgraber/karakeep-client.git"
```

Pin to a specific tag or commit when needed:

```bash
uv add "karakeep-client @ git+https://github.com/ahgraber/karakeep-client.git@v0.3.0"
```

For environment-only installs:

```bash
uv pip install "karakeep-client @ git+https://github.com/ahgraber/karakeep-client.git"
```

From source (recommended for development):

1. Clone the repository

2. Install in editable mode:

   ```bash
   uv sync --dev
   ```

Or, for a plain install:

```bash
uv sync
```

## Configuration

The client expects two environment variables (or you can pass them to the KarakeepClient constructor):

- KARAKEEP_API_KEY — your API key
- KARAKEEP_BASE_URL — base URL of your Karakeep instance (for example: <https://selfhosted.example.com>)

## Usage (quick start)

All client operations are asynchronous.
Typical usage with Python 3.11+:

```python
import asyncio
from karakeep_client.karakeep import KarakeepClient


async def main():
    client = KarakeepClient(api_key="YOUR_KEY", base_url="https://your.karakeep.instance", verbose=True)

    # Fetch first page
    page = await client.get_bookmarks_paged(limit=10)
    for b in page.bookmarks:
        print(b.id, getattr(b.content, "url", None))

    # Create a link bookmark
    new = await client.create_bookmark(bookmark_type="link", url="https://example.com", title="Example")
    print("created:", new.id)


asyncio.run(main())
```

## Demo

A demonstration script is included at `notebooks/karakeep_client_demo.py`.
It shows example flows for:

- Listing bookmarks
- Searching
- Creating link/text/asset bookmarks
- Uploading and retrieving assets

## Documentation

For user-facing docs and API reference, this project uses MkDocs + Material + mkdocstrings.

Install docs dependencies:

```bash
uv sync --group docs
```

Run a local docs server:

```bash
uv run --group docs mkdocs serve
```

Build static docs:

```bash
uv run --group docs mkdocs build
```

Build output is written to `site/`.

For self-hosted Docat packaging and upload handoff, see `docs/docat-handoff.md`.

## Notes

- Response validation: by default, responses are validated using Pydantic models defined in karakeep_client.karakeep.
  You can disable validation by passing `disable_response_validation=True` to the KarakeepClient constructor or to individual methods.
- Asset retrieval returns raw bytes (`Accept: */*`).
  Bookmark content types include link, text, asset, and unknown; helper functions attempt to extract canonical URLs.
- The client is asynchronous and built on httpx2; ensure you run it from an async context.

## Contributing

Contributions and fixes are welcome.
Please open issues or pull requests with clear descriptions and tests where appropriate.

### Releasing

This project uses [uv-ship](https://github.com/floRaths/uv-ship) to manage releases.
Install it as a uv tool:

```bash
uv tool install uv-ship
```

To cut a release:

```bash
# do a dry run first!
uv-ship --dry-run next <major | minor | patch>

# if everything looks good, ship it
uv-ship next <major | minor | patch>
```

This bumps the version in `pyproject.toml`, updates `CHANGELOG`, commits, tags, and pushes.
See `[tool.uv-ship]` in `pyproject.toml` for configuration.
