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
`LlmRuntime` is installed as-is. Streaming protocol, block assembly, retry policy, model discovery, and the `llm/stream` waterfall are entirely upstream code.

### DeepSeek adapter
The upstream `dsh-llm-deepseek` adapter is installed as-is. It registers the `deepseek-official` provider, implements the streaming contract over the DeepSeek API, handles context-window overflow mapping, and provides model catalog and reasoning effort metadata. No Edge-specific adapter code.

### Configuration via Worker environment
Edge configures the adapter through Worker environment variables instead of upstream's CLI flags or config files:

| Environment Variable | Default | Purpose|
|---|---|---|
| `DEEPSEEK_API_KEY` | — | Provider authentication (BYOK)|
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | API endpoint (custom deployments)|
| `DEEPSEEK_MODEL` | `deepseek-v4-flash` | Deployment default model, used for new sessions until the owner first picks a model (0.18.0, #240)|
| `DEEPSEEK_MAX_OUTPUT_TOKENS` | `256000` | Output token cap per request|
| `DEEPSEEK_REASONING_EFFORT` | `high` | Thinking depth (off/low/high/max)|
| `DEEPSEEK_STREAM_IDLE_TIMEOUT_MS` | `120000` | Max silence before stream abort|

All variables are validated at DO initialization (`deepseek.ts`). Invalid values throw immediately — no silent fallbacks.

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
- Retry policy (default: 5 retries, exponential backoff)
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
| DeepSeek adapter |  | One `ctx.plugin()` call + config|
| Env var configuration |  | `deepseek.ts` (~80 lines)|
| Model selection bridge |  | `model-selection-bridge.ts` (~60 lines)|
| Upload index |  | `do-upload-index.ts` (~40 lines)|

>
**Key observation**: The LLM subsystem is the most critical upstream capability and requires zero business-logic adaptation. All Edge-owned code is configuration mapping (env vars → plugin config) and storage delegation (filesystem → DO KV). The streaming protocol, adapter, assembly, and retry logic are 100% upstream.
