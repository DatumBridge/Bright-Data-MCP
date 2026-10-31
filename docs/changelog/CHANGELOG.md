# Changelog

## 2026-10-31

### Added

- **`GET /register`** for the Weaver remote tool gateway. Tenant admins can register this server's HTTPS origin and sync without DevSecOps deploy. Execute stays on `POST /mcp`.

## 2026-10-19

### Changed

- Lab/local defaults: `BRIGHTDATA_UNLOCKER_ZONE=web_unlocker2`, `BRIGHTDATA_SERP_ZONE=serp_api2` when vault/env omit the names. Only `BRIGHTDATA_API_KEY` is required to start. Redeploy `bright-data-mcp`. Override the names for non-lab Bright Data accounts.

## 2026-10-10

### Changed

- Bright Data tool text no longer starts with `[UNTRUSTED_WEB_CONTENT]`. `search_engine` and `search_engine_batch` return `isError` when the Unlocker body is empty or Bright Data sets `x-brd-error` / `x-luminati-error`. The error text includes the zone and diagnostic headers. Scrapes with `success: false` are `isError` as well. Redeploy `bright-data-mcp`.

## 2026-10-02

### Changed

- `search_engine` and `search_engine_batch` request Markdown (`data_format=markdown`) for every engine, including Google. They no longer add `brd_json=1` or `data_format=parsed_light`. A JSON body with organic hits is still returned as JSON. Markdown or HTML is returned as text, so a non-JSON page is a successful tool result.
- `search_serp` defaults `brd_json` to false. Deep Agent calls that send only `query` take the fast page fetch. Set `brd_json=true` to request Bright Data's parsed JSON.

## 2026-10-01

### Changed

- Unlocker scrapes (`scrape_as_markdown`, `scrape_as_html`, `scrape_url`, `scrape_batch`, `extract`) now echo the Bright Data zone and pass through diagnostic response headers (`x-brd-*`, `x-luminati-*`, `content-type`, `content-length`). The text after `--- content ---` is the decoded response body, unmodified except the existing character cap.
- `success` is false when Bright Data sets `x-brd-error` or `x-luminati-error`, including HTTP 200 with an empty body. The body is still returned so Lab and Production can be compared.

## 2026-09-26

### Changed

- Each Bright Data MCP tool advertises its own `_meta.capabilities` on `tools/list` (`<tool name>` plus a family such as `search` or `social_media`). A shared `bright_data` tag is not applied to every tool.

## 2026-09-05

### Changed

- Rapid default tools aligned with official Bright Data MCP: `search_engine`, `scrape_as_markdown`, `search_engine_batch`, `scrape_batch` (+ DatumBridge aliases `scrape_url` / `search_serp` / `bright_data_health`)
- `session_stats` moved to Pro / `advanced_scraping` only (no longer Rapid)
- Group base tools are `search_engine` + `scrape_as_markdown` only
- `business` group matches official catalog (booking stays in `travel` only)
- `research` group is GitHub file only; `web_data_reuter_news` / `web_data_reddit_comments` remain Pro extras via `datasets.json`
- Catalog reference updated to https://docs.brightdata.com/products/mcp-server/tools

### Removed

- **`discover` tool** — Bright Data Discover API returns `HTTP 410: Discover API is no longer available`. Use `search_engine` / `search_engine_batch` instead. Deleted `internal/brightdata/discover.go` and MCP registration.

### Added

- Docs note: hosted `https://mcp.brightdata.com/sse?token=…` is optional; Weaver uses this Go HTTP MCP

## 2026-08-12

### Added

- Rapid tools at introduction: `search_engine`, `scrape_as_markdown`, plus Pro tools `scrape_as_html`, `scrape_batch`, `search_engine_batch`, `extract`, `session_stats` (Rapid/Pro split refined on 2026-09-05)
- 50 `web_data_*` dataset tools via `datasets/v3/trigger` + snapshot polling
- `list_dataset_fields`, `search_dataset` for searchable LinkedIn datasets
- 13 `scraping_browser_*` tools (go-rod + Bright Data CDP)
- `BRIGHTDATA_PRO_MODE`, `BRIGHTDATA_GROUPS`, `BRIGHTDATA_TOOLS` tool filtering
- Embedded dataset catalog from official `@brightdata/mcp`

### Changed

- Default registration is Rapid mode (core search/scrape + legacy aliases + health)
- `scrape_url` tool args aligned with Web Unlocker API (`format=raw|json`, optional `data_format`)

### Fixed

- Docker/deploy build failed: `go:embed data/datasets.json` missing because `.gitignore` rule `data/` excluded `internal/brightdata/data/` from git clone

### Removed

- N/A (see 2026-09-05 for `discover` removal)
