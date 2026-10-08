# Compaction
Edge adaptation of the upstream context window management system.

Upstream reference: [Compaction](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/compaction)

## What Upstream Provides

Compaction keeps long sessions within the model's context window by summarizing older conversation segments and replacing them with compressed summaries. It follows the capability seam pattern with three tiers:

- **CompactionEngine** (`ctx.compaction`, `dsh-compaction`) — service definition: trigger policy, range selection, lock semantics, durable event lifecycle (`compaction/start` → `compaction/summary` → `compaction/end`).
- **BasicCompactionEngine** (`dsh-compaction-basic`) — provider: implements the engine with LLM-based summarization. Triggers on `pressure` (normal threshold) or `context-overflow` (provider-confirmed, more aggressive). Runs during `agent/pre-step` before request derivation. Configurable via `thresholdRatio` (default 0.8), `retainRatio` (default 0.16), and per-model `modelPolicies` overrides.
- **ToolResultPruner** (`dsh-compaction-tool-result-pruner`) — optional pre-compaction step: deterministically trims text-heavy tool results (middle-slice, preserving block order) before range selection, potentially recovering enough space to skip full summarization.

Compaction events are log-only — the summary appears as a `user/message` with a `surfaceOp: replace` directive that shadows the original range. The operation is bracketed by start/end lock events to detect incomplete compactions across crashes.

### Summarization mechanics (upstream 0.1.5)

The summarization call replays the system prompt, tool schemas, and shadowed-region messages byte-for-byte from the last routed request — reusing the provider's warm KV prefix cache — followed by one final instruction requesting a structured checkpoint. Only returned text enters the checkpoint; reasoning and tool calls are excluded. The call sets `GenerateOptions.purpose` to `'compaction'` with an 8192-token output cap.

## What Edge Changed

### All compaction plugins
Upstream image offload (`dsh-compaction-image-offload`, since 0.23.0, [#287](https://github.com/pawaca/dsh-edge/pull/287)) is also installed as-is: when the DeepSeek adapter reports `IMAGE_OFFLOAD_REQUIRED` (a request's images exceed the route budget, by default 600 images per request), it marks the oldest occurrences offloaded with one `image/offload` session event and the request retries. Edge persistence stores the event like any other, and a cold resume folds it into the surface.

Both `BasicCompactionEngine` and `ToolResultPruner` are installed as-is with zero Edge-specific code. No configuration overrides, no adapter, no patches. Compaction uses the same LLM provider (DeepSeek) that handles regular turns, so it works automatically once `LlmRuntime` is available. Since 0.22.0 ([#279](https://github.com/pawaca/dsh-edge/pull/279)) the upstream `/compact` command (`dsh-command-compact`) compacts a session on request through `compaction.compactNow`; it takes no arguments and reports how many history items it compacted.

## What Edge Did NOT Change

- Trigger policy (pressure threshold, context-overflow detection)
- Range selection algorithm (balanced tool call/result pairs, system/message at surface node 0 never shadowed)
- LLM summarization and summary event format
- Tool result pruning strategy (Unicode code point measurement, middle-slice)
- Lock semantics and crash recovery (stale orphan detection across `session/end-seed` boundaries)
- Compaction events (`compaction/start`, `compaction/summary`, `compaction/end`, `compaction/prune`)
- Overflow recovery (`agent/request-error` listener retries after surface replacement generation advances)

## Performance Characteristics

### When compaction triggers
Compaction runs at `agent/pre-step` — before each model request — when the context window is under pressure. The engine first tries tool result pruning (cheap, no LLM call). If pruning doesn't free enough space, it selects a range of older events and generates a summary via an LLM call. This adds one extra LLM round-trip to the step, typically 2–5 seconds.

### Compaction vs chunk packing
These are independent optimizations solving different problems:

| Concern | Compaction | Chunk Packing |
|---|---|---|
| Problem | Context window overflow | DO SQL row count limits |
| Layer | Model context (surface events) | Storage (persistence rows) |
| Mechanism | LLM summarization + surface replace | Merge consecutive chunk events into single rows |
| Owner | Upstream `BasicCompactionEngine` | Edge `DurableObjectSessionPersistence` |
| Trigger | Context pressure at pre-step | Every event batch write |
| Codec | N/A | Edge-owned `chunk-rows.ts` (adapted from upstream, which removed the public export in 0.1.5) |

Compaction reduces what the model sees. Chunk packing reduces how many rows the database stores. Both can operate on the same session independently.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| BasicCompactionEngine | Upstream plugin | One `ctx.plugin()` call |
| ToolResultPruner | Upstream plugin | One `ctx.plugin()` call |

> **Key observation**: Compaction is a pure upstream capability with zero Edge adaptation. The engine, pruner, trigger policy, and event lifecycle are all upstream code. Edge only provides the two `ctx.plugin()` install lines — the smallest possible integration.
