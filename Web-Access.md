# Web Access
Edge adaptation of the upstream web search and fetch capability.

Upstream reference: [Web Access documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web)

## What Upstream Provides

The web access subsystem gives the model two tools for retrieving information from the internet:

  - **`web_search`** — sends search queries to a configured provider, returns an answer snippet + ranked source URLs. Multi-query support (up to 5 concurrent queries per tool call).
  - **`web_fetch`** — retrieves the full content of a URL, converts HTML to model-readable text, truncates to a configurable character limit. Handles redirects, blocked URLs, and content-type detection.

Three packages compose the capability:

  - **WebRuntime** (`ctx.web`) — capability seam with provider registries for both search and fetch. Provider selection, cancellation, and error handling.
  - **DeepSeekWebSearch** — search provider calling the DeepSeek search API (Anthropic-compatible endpoint).
  - **ToolWeb** — registers the model-facing tools. Configurable: `{ search: boolean, fetch: boolean }` controls which tools are exposed.

## Current Edge Status: Both Tools Enabled

Both `web_search` and `web_fetch` are installed and operational.

### Web search (since v0.3.0)

`installEdgeWebSearch()` installs all three packages with `{ search: true, fetch: true }`:

  - `WebRuntime` — search and fetch providers set to DeepSeek
  - `DeepSeekWebSearch` — configurable base URL via `DEEPSEEK_SEARCH_BASE_URL` env var
  - `ToolCallTimeoutPolicy` — enforces per-call timeouts
  - `ToolWeb` — both `web_search` and `web_fetch` tools registered

### Web fetch (since v0.8.0)

Enabled in [#118](https://github.com/pawaca/dsh-edge/pull/118). The upstream `web_fetch` tool works natively on Workers:

  - **HTTP client**: Workers' built-in `fetch()` API handles redirects and content types.
  - **HTML-to-text**: upstream's `dsh-web-fetch-http` converter (Turndown-based) is pure JS and runs in the Worker runtime via a patch for Workers compatibility.
  - **URL validation**: upstream's URL validator blocks private/local network access. `web_fetch` errors report `WEB_BLOCKED_URL` for SSRF-sensitive targets.
  - **Approval** (0.16.0): `web_fetch` is gated by the global Edge approval mode — `never` (default) or `ask`. See [Approval](Approval).
  - **Content limits**: configurable character limit for fetched content.

## What Edge Did NOT Change

  - WebRuntime capability seam (provider selection, cancellation, error handling)
  - DeepSeek search provider implementation
  - `web_search` tool schema, multi-query support, source formatting
  - `web_fetch` tool schema, HTML conversion, URL blocking
  - ToolCallTimeoutPolicy enforcement

## Performance Characteristics

### Search latency

Each `web_search` call makes an HTTP request to the DeepSeek search API. Latency is dominated by the external API response time (typically 500ms–2s). Multiple queries within one tool call run concurrently (up to 5). The timeout policy enforces an upper bound.

### Fetch latency

Each `web_fetch` call makes an HTTP request via Workers `fetch()`, converts HTML to text, and truncates. Latency depends on the target site's response time. Complex pages (SPAs, JS-rendered content) return only the server-rendered HTML, not client-side rendered content.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| WebRuntime | Reuse | ✅ Installed |
| DeepSeekWebSearch | Reuse | ✅ Installed |
| ToolWeb | Reuse | ✅ `{ search: true, fetch: true }` |
| `web_search` | Reuse | ✅ Operational |
| `web_fetch` | Reuse | ✅ Operational (patched for Workers) |

## TODO

> **Evaluate Browser Rendering for rich page content.** For JS-rendered pages that Workers `fetch()` can't handle, Cloudflare's Browser Rendering API provides a headless Chromium. Requires Workers Paid plan. Would need a custom `WebFetchProvider` that renders the page and extracts text.
