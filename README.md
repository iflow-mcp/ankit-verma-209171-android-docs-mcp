# Android Docs MCP Server

An MCP (Model Context Protocol) server that gives AI agents direct access to [developer.android.com](https://developer.android.com/) — search docs, look up API references, browse packages, and check release notes.

## Prerequisites

- [Bun](https://bun.sh/) v1.1+

## Install

```bash
bun install
```

## Usage

### VS Code (recommended)

The repo includes `.vscode/mcp.json` — VS Code will auto-detect the server. Open the MCP panel and start **android-docs**.

### Manual / stdio

```bash
bun run start
```

The server communicates over stdio using the MCP protocol.

### Claude Desktop / other clients

Add to your MCP config:

```json
{
  "mcpServers": {
    "android-docs": {
      "command": "bun",
      "args": ["run", "/absolute/path/to/android-docs-mcp/src/index.ts"]
    }
  }
}
```

## Tools

### `search_android_docs`

Search across all Android documentation.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | *(required)* | Search query |
| `max_results` | number | 10 | Max results (1–30) |

### `get_android_doc_page`

Fetch and parse any developer.android.com page into Markdown.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | Full URL to a developer.android.com page |

### `get_api_reference`

Look up API reference for a specific class by fully-qualified name.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `class_name` | string | *(required)* | FQCN (e.g., `android.app.Activity`) |
| `language` | `"java"` \| `"kotlin"` | auto | Defaults to kotlin for AndroidX, java for platform |

### `list_android_packages`

List available packages from the official package index.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `type` | `"platform"` \| `"androidx"` | `"androidx"` | Package set |
| `language` | `"java"` \| `"kotlin"` | `"java"` | Doc language |
| `filter` | string | — | Substring filter (e.g., `"compose"`) |

### `get_release_notes`

Fetch Jetpack library release notes.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `library` | string | *(required)* | Library name (e.g., `compose`, `lifecycle`) |
| `version` | string | — | Filter to a specific version |
| `max_entries` | number | 5 | Max entries (1–50) |

## Configuration

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `CACHE_TTL_MS` | `86400000` (24h) | Cache time-to-live in milliseconds |

## Architecture

```
src/
├── index.ts              # MCP server entrypoint
├── lib/
│   ├── cache.ts          # In-memory LRU cache (500 entries, 24h TTL)
│   ├── fetcher.ts        # HTTP fetch with retry + cache integration
│   ├── parser.ts         # HTML → Markdown (cheerio + turndown)
│   └── url-resolver.ts   # FQCN → URL mapping
└── tools/
    ├── search.ts         # search_android_docs
    ├── get-doc.ts        # get_android_doc_page
    ├── get-api-reference.ts  # get_api_reference
    ├── list-packages.ts  # list_android_packages
    └── get-release-notes.ts  # get_release_notes
```

## License

MIT
