# Session

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

In 0.35.0, Session list summaries use upstream summary keys. Complete projections, including statistics and todos, remain available through the dedicated Session API. Do not infer that a projection is absent because it is omitted from a list summary.

Edge adaptation of the upstream event-sourced session log.

Upstream reference: [Session](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## What Upstream Provides
The Session is an **append-only log of typed events** — the single source of truth for all agent interaction history. LLM message history is derived from this log, never stored separately. Key concepts:

 - **SessionEventMap** — merge-extensible event vocabulary: turn/step boundaries, user/assistant messages, tool calls/results, request headers, goal changes, and more.
 - **Surface events** — four event types (`system/message`, `user/message`, `assistant/message`, `tool/result`) carry `surfaceOp` metadata declaring how they enter the derived message history (append or replace range). `system/message` holds the rendered system prompt as surface node 0 with protected-head semantics.
 - **deriveMessages()** — cached projection from event log to model-visible `Message[]`. Rebuilt on surface rewrites; messages are frozen. Empty system nodes project to no message.
 - **Compact assistant streams** — each `assistant/message` embeds its timed stream directly, eliminating the need for separate `assistant/chunk` event rows at the model-visible layer (chunk events remain in the raw log for replay fidelity).
 - **Session format versioning** — `SESSION_FORMAT_VERSION` names the current logical format (currently V3). The `sessionFormatCatalog` contains a chain of adjacent migrations (V0→V1→V2→V3) that restore older formats transparently when a session is opened.
 - **Persistence contract** — events must be losslessly JSON-serializable, contiguous in seq, and complete. Backends persist through the `SessionHandle` write-handle API: `create()` or `open(id, 'write')` takes single-writer ownership, and only a resolved `flush()` promises crash survival.
 - **Cordis API** (`ctx.sessions`) — create, fork, flush, dispose lifecycle. Events broadcast via `session/event`.

## What Edge Changed

### **Direct Reuse** SessionStore plugin
`SessionStore` is installed as-is. The event log, append validation, surface management (including the V3 system-head protection), message derivation, fork logic, and flush contract are entirely upstream code.

### **Replacement** Persistence backend
Upstream persists sessions as JSONL files on the local filesystem. Edge replaces this with `DurableObjectSessionPersistence` backed by DO SQL tables, implementing the upstream `SessionPersistence` interface through the `SessionHandle` contract. See the [Session Persistence](Session-Persistence) page for details.

### **Edge-owned** Chunk row codec
The upstream `decodeStorageRecord` and `packChunkRuns` codec — used to compress consecutive `assistant/chunk` deltas into single packed rows — was removed from the `dsh-session` public API in 0.1.5. Edge vendors its own copy in `chunk-rows.ts` (~260 LOC), adapted from the upstream implementation, to preserve the DO SQL row-packing optimization. Removal condition: when upstream re-exports the codec or Edge moves to a different storage encoding.

### **Direct Reuse** Format migration catalog
Edge imports `sessionFormatCatalog` from `@deepseek-ai/dsh-session-format-catalog` to open sessions stored in older formats (V0/V1/V2). The V2→V3 migration promotes `header.system` into `system/message` surface events, remaps local sequence references, translates PTC vocabulary, and canonicalizes envelopes — all handled by the upstream library with zero Edge code.

### **Edge-owned** Fork entry point (0.30.0)
The Edge serves `session.fork` itself (see [HTTP Server](HTTP-Server)). Since 0.30.0 ([#377](https://github.com/pawaca/dsh-edge/pull/377), closes [#349](https://github.com/pawaca/dsh-edge/issues/349)) it follows upstream's session controller:

 - an `atSeq` is the exact inclusive cut; an event that does not exist is refused with `session/fork-unavailable`, and an `atSeq` that is not a non-negative safe integer with `gateway/bad-request`;
 - an omitted `atSeq` selects the latest completed-turn prefix;
 - upstream's `buildForkSeed` marks the cut and closes a turn left open as forked, and the fork keeps its parent lineage;
 - `allowMigration` is accepted. The Edge migrates every stored session when its Durable Object starts, so a fork never meets one that still needs migration.

A stored source is read only through the cut, and a seed above 8,192 events or 8 MiB is refused rather than materialized.

### **Transport Bridge** Event delivery
Upstream clients observe events in-process via `ctx.on('session/event')`. Edge captures events through this same cordis hook and delivers them to the browser as `session/event` WebSocket frames via `publishSessionEvent()`.

## What Edge Did NOT Change

 - Event types, their schemas, and the `SessionEventMap` vocabulary
 - Surface event semantics (including V3 system-head protection and replacement validation)
 - Compact assistant stream embedding inside `assistant/message` events
 - Session fork boundaries and seed handling (including `isSeeded`, `inheritedEventCount`, `ownEvents()`)
 - Append validation (JSON serializability, contiguous seq, surface constraints, `header.system` rejection)
 - Flush/checkpoint contract
 - Format migration chain (V0→V1→V2→V3 via `sessionFormatCatalog`)

## Performance Characteristics

### Event append
`session.append()` is synchronous — it validates, pushes to the in-memory log, and broadcasts to cordis listeners. The persistence write happens asynchronously through the `SessionHandle` write path. This matches upstream's contract: append is fast; durability is a separate checkpoint.

### Message derivation
`deriveMessages()` rebuilds the message array from the surface projection. The result is cached and only invalidated on surface rewrites (compaction). For most events (chunks, tool calls), the cache is untouched. Cost: O(surface events) on first call or after rewrite; O(1) on subsequent reads.

### Event broadcast fan-out
Each appended event synchronously notifies all `session/event` listeners: `SessionProjectionRegistry.drive()`, the `onChanged` projection buffer, `GoalRoundDriver`, and Edge's own `publishSessionEvent` delivery chain. All listeners are synchronous and constant-time per event.

### Format migration on open
Opening a V0/V1/V2 session runs the format migration chain once. The V2→V3 migration inserts `system/message` events and remaps sequence references — a per-session one-time cost proportional to the number of request headers in the log. After migration, the session operates at V3 natively.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| SessionStore | **Reuse** | One `ctx.plugin()` call |
| Persistence backend | **Replace** | DurableObjectSessionPersistence via SessionHandle |
| Chunk row codec | **Vendor** | ~260 LOC in `chunk-rows.ts` (upstream codec removed from public API) |
| Format migration | **Reuse** | `sessionFormatCatalog` (V0→V3 chain) |
| Event delivery | **Bridge** | publishSessionEvent → WebSocket |

> **Key observation**: The Session is the foundational data structure of the entire system — every subsystem (goal, title, projection, compaction) builds on top of its event log. Edge treats it as a black box: install the plugin, replace the storage backend, bridge the event delivery. The V3 format upgrade (system-head promotion, compact streams, canonical envelopes) was absorbed entirely through upstream package upgrades with zero Edge-specific adaptation beyond the vendored chunk codec.
