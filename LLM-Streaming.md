# LLM Streaming
Edge adaptation of the upstream model streaming and provider abstraction layer.

Upstream reference: [LLM Streaming](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/llm-streaming)

## What Upstream Provides

The LLM subsystem (`ctx.llm`) provides the complete model interaction stack:

- **LlmRuntime** — provider registration, model catalog, call preparation, retry policy, and the `llm/stream` waterfall that dispatches every request.
- **Adapter contract** — each provider implements `stream()`, emitting a closed union of `StreamChunk` types (text-delta, reasoning-delta, tool-call-delta, usage, finish). Strict ordering: usage before finish, no chunks after termination.
- **BlockAssembler** — incrementally assembles raw chunks into complete `ContentBlock` objects and a frozen assistant `Message`.
- **Model selection** — three-level resolution: per-session log → deployment default → adapter default. Catalog is advisory — adapters accept unlisted model ids.
- **Token accounting** — disjoint counts: input, output, cache-read, cache-write, reasoning (informational only).

## What Edge Changed

### LlmRuntime
`LlmRuntime` is installed as-is. Streaming protocol, block assembly, retry-policy resolution, model discovery, and the `llm/stream` waterfall are entirely upstream code.

Since upstream 0.2.0 one adapter call is one provider attempt: retrying a failed request is the job of `@deepseek-ai/dsh-llm-retry`, which answers `agent/request-error` at a durable step boundary. Edge mounts it unmodified since 0.20.0 ([#262](https://github.com/pawaca/dsh-edge/pull/262)). The DeepSeek provider's default normal-mode policy applies: a rate limit, server error, timeout, transport error, or empty response is retried within the turn up to five times, waiting 0.5–10 s or as long as the provider's `Retry-After` asks; each retry is logged (`llm/retry`, `llm/retry-started`) before its wait. An error a retry cannot fix, such as an unknown model (404), is not retried.

### DeepSeek adapter
Since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)) Edge mounts the upstream `@deepseek-ai/dsh-llm-deepseek-api-key` plugin; upstream 0.2.0 split `dsh-llm-deepseek` into an API-key and an account variant, and Edge declines the account sign-in. The plugin registers the `deepseek-official` provider and speaks only DeepSeek's Anthropic-compatible Messages API (`<baseURL>/v1/messages`). It handles context-window overflow mapping and provides the model catalog and reasoning-effort metadata. The adapter itself is unmodified; Edge adds three thin pieces (`src/edge-llm-settings.ts`, `src/fetch-redirect-error.ts`):

  - **Live settings.** Upstream 0.2.0 providers take live configuration from the plugin Loader entry. Edge has no Loader, so it registers the provider's settings namespace itself under the upstream entry id `llm-deepseek` (the deployment values are its base), names the provider's fiber as that entry so the Models page finds it, and commits each saved change into the running provider. Models page edits made on 0.18, stored under `llm-deepseek`, keep applying.
  - **Legacy endpoint mapping** (0.19.0, [#246](https://github.com/pawaca/dsh-edge/pull/246)). DeepSeek's OpenAI-compatible root, which 0.18 used, answers 404 on the Messages wire. `https://api.deepseek.com`, `/v1`, and `/beta` map to `https://api.deepseek.com/anthropic`, both in `DEEPSEEK_BASE_URL` and in a Base URL saved on the Models page (rewritten once on start, so the page shows the value in use). Any other endpoint, such as a gateway, is kept; if it answers 404, the turn's error adds a hint that the endpoint may not serve the Messages API and where to change it (the Models page or `DEEPSEEK_BASE_URL`). The hint does not repeat the endpoint, which may carry a credential.
  - **`redirect: 'error'`.** Workers `fetch()` rejects this mode, which upstream providers use to refuse redirects. One shim imported first by the Worker entry serves it as the Fetch standard defines: request without following, and fail as a network error when a redirect arrives.

### Other providers (0.26.0, [#300](https://github.com/pawaca/dsh-edge/pull/300))

Edge mounts upstream `@deepseek-ai/dsh-llm-pi-ai` on its Loader entry id `llm-pi-ai`, the namespace the Models page edits, and registers `@deepseek-ai/dsh-llm/typert`, so the page's `llm.listConfigurableProviders`, `llm.listProviders`, and `llm.discoverModels` reach the upstream `LlmRuntime`. A route speaks OpenAI chat completions, OpenAI responses, or Anthropic messages at an HTTP(S) Base URL; its key is stored by the credentials service (DO KV) under the route's `apiKeyEnv`. No route exists by default.

  - **Loader parity.** `commitVolatile` now emits `loader/volatile-update` after a volatile-only save, filtered to the plugin's running fiber (`fiber.ctx.fiber`, not the handle `ctx.plugin()` returns), and runs the provider's `internal/config` check on save. Without the notice pi-ai never registered a saved route, and DeepSeek's saved retry policy never reached its running route. Settings values are frozen, so the provider dict is resolved from a copy.
  - **Credential boundary.** The settings document is plain text, so a route's Base URL may not carry credentials, a query, or a fragment; headers are an allowlist (`HTTP-Referer`, `Referer`, `X-Title`, `OpenAI-Organization`, `OpenAI-Project`, `anthropic-beta`); every route names its own key, never `DEEPSEEK_*`, `MCP_TOKEN_*`, or `DSH_EDGE_*` (without one pi-ai would read `process.env`, where Workers expose the deployment's secrets); a route id another adapter serves is refused.
  - **Not offered.** Providers that authenticate through a local login or local credential files (GitHub Copilot, OpenAI Codex, Bedrock or Vertex local credentials). Session titles stay on DeepSeek.

### Configuration via Worker environment
Edge configures the adapter through Worker environment variables instead of upstream's CLI flags or config files:

| Environment Variable | Default | Purpose|
|---|---|---|
| `DEEPSEEK_API_KEY` | — | Provider authentication (BYOK)|
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com/anthropic` | Messages API endpoint (custom deployments). DeepSeek's legacy roots map to the default (0.19.0)|
| `DEEPSEEK_MODEL` | `deepseek-flash` | Deployment default model, used for new sessions until the owner first picks a model (0.18.0, [#240](https://github.com/pawaca/dsh-edge/pull/240); DeepSeek-V4.1-Flash since 0.19.0)|
| `DEEPSEEK_MAX_OUTPUT_TOKENS` | `256000` | Output token cap per request|
| `DEEPSEEK_REASONING_EFFORT` | `high` | Thinking depth (off/low/high/max)|
| `DEEPSEEK_STREAM_IDLE_TIMEOUT_MS` | `120000` | Max silence before stream abort|

All variables are validated at DO initialization (`deepseek.ts`). Invalid values throw immediately — no silent fallbacks.

### Model catalog
Since 0.19.0 the upstream catalog is DeepSeek-V4.1-Flash (`deepseek-flash`, image input) and V4 Pro (`deepseek-v4-pro`); upstream removed V4 Flash and the vision preview. Existing sessions keep the model they recorded, and the DeepSeek API still accepts the 0.18 ids. A Models page edit made on 0.18 stores the whole model list, so such an instance may still list the 0.18 ids.

Since 0.33.0 ([#394](https://github.com/pawaca/dsh-edge/pull/394), upstream rc.3) the provider lists models from DeepSeek's official `GET /models` when the model list is the built-in catalog and the Base URL is the official one; a customized list or another endpoint requests nothing. The first model request after the Durable Object starts waits up to 5 seconds (`modelsTimeoutMs`), a listing older than 10 minutes (`modelsMaxAgeMs`) refreshes in the background, and a failed listing keeps the last good one or the built-in catalog. Both settings appear on the Models page. The built-in catalog's context window is 1,048,576 tokens (was 1,000,000).

### Model selection persistence
`EdgeModelSelectionBridge` persists per-session model selections to DO KV (`dsh-edge:session-model:{id}`). Upstream stores selections in the local filesystem. The bridge provides an in-memory cache with async KV fallback, matching upstream's three-level resolution: session log → saved selection → default.

The default comes from the upstream `agentDefaultModel` seam, which Edge implements as `EdgeAgentDefaultModel` in DO KV (`dsh-edge:agent-default-model`). As upstream, the latest model picked in any session becomes where new sessions start; `DEEPSEEK_MODEL` is only the starting value until the owner first picks. The new default is adopted only after the KV write succeeds, so a failed save keeps the prior default (0.18.0, #240). See [User Settings](User-Settings).

### File upload index
`DurableObjectUploadIndex` + `DeepSeekFileStore` track image attachments uploaded to the DeepSeek API. Upstream uses a local filesystem index; Edge uses DO KV (`dsh-edge:file-upload-index`).

### Attachment storage tiers
Edge supports two image storage backends. The first backend used is pinned per owner instance (`dsh_edge_attachment_state`), so claiming or upgrading cannot strand existing image references:

| Instances | Backend | Storage | Limit|
|---|---|---|---|
| New installs, and pre-image deployments | `temporary-do` | DO SQL table, 512 KiB chunks | 64 MiB per instance|
| Existing instances already pinned to R2 | `private-r2` | Private Cloudflare R2 bucket | No Edge-imposed total cap|

Since 0.18.0 (#229, #231) the installer stores new installs' images in the Durable Object and never asks for R2; updates keep the marked or bound backend, so an R2 instance stays on R2. If a pinned R2 binding is missing, the attachment store fails with an error rather than switching backends.

Both backends accept the same image formats and sizes at upload (PNG/JPEG; 4 per message; 3.5 MiB each; 7 MiB total). The difference is durability and capacity — DO storage is tied to the Durable Object's lifecycle, while R2 provides independent object storage.

## What Edge Did NOT Change

- Streaming protocol (StreamChunk union, ordering invariants)
- Adapter contract (10 invariants, single-attempt-per-call)
- Block assembly and message freezing
- Retry policy resolution (default: 5 retries, exponential backoff). Applied by `dsh-llm-retry`, mounted since 0.20.0
- Token accounting and billing calculation
- Model catalog and reasoning effort resolution
- `llm/stream` waterfall interception

## Performance Characteristics

### Streaming latency
The streaming path is: browser → Worker → DO → DeepSeek API → SSE chunks back through the same chain. Edge adds one network hop (Worker → DO) vs upstream's direct connection, but this is within Cloudflare's internal network (sub-millisecond). The dominant latency is the DeepSeek API's time-to-first-token (typically 500ms–2s depending on model and reasoning effort).

### Idle timeout
The stream idle timeout (`DEEPSEEK_STREAM_IDLE_TIMEOUT_MS`, default 120s) aborts the request if no chunks arrive within the window. This protects against hung API connections. The value is clamped to `MAX_TIMER_DELAY_MS` (2,147,483,647ms) — a V8 timer limit.

### BYOK model
Edge uses a Bring Your Own Key model — the user provides their DeepSeek API key via `DEEPSEEK_API_KEY` env var or the credentials UI. No Edge-side token metering or billing. API costs are between the user and DeepSeek directly.

## Architecture Summary

| Component | Category | Edge Code|
|---|---|---|
| LlmRuntime |  | One `ctx.plugin()` call|
| DeepSeek adapter |  | `edge-llm-settings.ts`: mount, live settings, 404 hint|
| `redirect: 'error'` shim |  | `fetch-redirect-error.ts` (~20 lines)|
| Env var configuration |  | `deepseek.ts` (~100 lines, including the legacy endpoint mapping)|
| Model selection bridge |  | `model-selection-bridge.ts` (~90 lines)|
| Upload index |  | `do-upload-index.ts` (~90 lines)|

>
**Key observation**: The LLM subsystem is the most critical upstream capability and requires zero business-logic adaptation. All Edge-owned code is configuration mapping (env vars and the `llm-deepseek` settings namespace → plugin config), storage delegation (filesystem → DO KV), and one Fetch-standard shim. The streaming protocol, adapter, and assembly are 100% upstream; request retries are upstream `dsh-llm-retry` (0.20.0).
