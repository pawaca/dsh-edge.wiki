# Web Access

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

0.35.0 keeps Workers-native fetch, per-hop URL checks and the existing strictly-public platform flag. URL checks do not resolve or pin DNS. Public fetching passed bounded staging acceptance; private-resolving DNS boundaries remain unverified. This does not claim live acceptance of every search provider.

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

### DeepSeek Search and Fetch APIs (0.27.0, opt-in)

Since [#327](https://github.com/pawaca/dsh-edge/pull/327) the Edge also mounts upstream's `dsh-web-deepseek-api`, which sends search and fetch to DeepSeek's own Search and Fetch APIs (default base `https://api.deepseek.com/v1/tools`). The owner switches to it with "Use the new Web Search API" on the web search card (Settings → Built-in plugins → Settings, upstream's `client-ui-settings-web-search`), through two Edge-registered settings namespaces, `web` and `web-deepseek-api`.

  - **Off by default.** These APIs may bill separately from model tokens and need an entitlement, so the shipped selection stays Messages search with fetch from the Worker; both stay mounted and selectable.
  - **Fetch leaves the Worker.** With the switch on, DeepSeek fetches the page and the Worker sends only the target URL, which narrows the SSRF surface and the egress, and no auxiliary model request is made.
  - **Credential.** Each operation resolves the DeepSeek key the Models page stores (`DEEPSEEK_API_KEY`) through the credential seam; nothing new is stored. A literal `apiKey` in the settings is refused, because settings are plain text, and `apiKeyEnv` may not name another `DEEPSEEK_*`, `MCP_TOKEN_*`, or `DSH_EDGE_*` key.
  - **Destination.** The base must be an HTTP(S) URL without credentials, a query, or a fragment, and the plugin refuses a redirect before contacting its target.
  - **Validation.** `web` accepts only the four providers the Edge mounts; a stored section that stops passing is discarded on start instead of failing the instance. Tested against a recording stand-in, not yet against `api.deepseek.com`.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| WebRuntime | Reuse | ✅ Installed |
| DeepSeekWebSearch | Reuse | ✅ Installed |
| ToolWeb | Reuse | ✅ `{ search: true, fetch: true }` |
| `web_search` | Reuse | ✅ Operational |
| `web_fetch` | Reuse | ✅ Operational (patched for Workers) |
| `dsh-web-deepseek-api` | Reuse | ✅ Installed (0.27.0), off until the owner switches to it |

## TODO

> **Evaluate Browser Rendering for rich page content.** For JS-rendered pages that Workers `fetch()` can't handle, Cloudflare's Browser Rendering API provides a headless Chromium. Requires Workers Paid plan. Would need a custom `WebFetchProvider` that renders the page and extracts text.
