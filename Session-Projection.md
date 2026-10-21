# Session Projection
Edge adaptation of the upstream log-derived state projection system.

Upstream reference: [Session Projection documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session-projection)

## What Upstream Provides
Session projection is a capability seam that lets domain plugins supply clients with derived state values computed from the committed session event log. It has two services:

 - **SessionProjectionRegistry** (`ctx.sessionProjections`) — drives computation: subscribes once to `session/event`, calls each registered unit's synchronous `apply()` on every committed event. Provides `snapshot()` for consistent reads, `checkpoint()` for persistence, and `restore()` for cold-log refolding.
 - **SessionProjectionCache** (`ctx.sessionProjectionCache`) — persistence layer: throttled write-behind checkpointing, zero-I/O listing reads via `cachedSnapshot(header, inheritedEventCount)`, cold-session synchronous refold via `coldSnapshot(meta, inheritedEventCount, events)`, and prepared-session hydration via `hydratePrepared()`. Cleans up on `session/disposed`.

Domain plugins register projection units (e.g., GoalService registers `'goal'`, SessionTitleService registers `'title'`). Each unit's `apply()` must be synchronous, return plain JSON, and preserve reference identity when the event doesn't affect its state. Units declare a `stateVersion` integer for cache invalidation — when a unit bumps its version, the cache discards stale checkpoints and recomputes from events.

## What Edge Changed

### **Direct Reuse** Both services
`SessionProjectionRegistry` and `SessionProjectionCache` (v0.1.2-rc.1) are installed as-is. The registry drives computation, the cache handles persistence via `storageDomain` (backed by `DurableObjectStorageBackend`). All projection unit registrations (goal, title, sessionListMetadata) come from upstream plugins. Since 0.22.0 ([#281](https://github.com/pawaca/dsh-edge/pull/281)) upstream `dsh-session-stats` (`sessionStats`: whole-session turn and step counts and model, tool, first-token, and decode times) is mounted for the Web chat view. Its state is fixed-size, lives in the session's existing cache document, and folds from the log a resumed session already loads, so it adds no storage reads. Since 0.27.0 ([#312](https://github.com/pawaca/dsh-edge/pull/312)) upstream `dsh-session-turn-outline` (`turnOutline`) is mounted too, for the chat view's turn list. Upstream caps each entry (a 50-character prompt preview and a 120-character response preview), about 386 bytes per turn in the worst case; a test folds 4,000 worst-case turns and checks they stay under 2 MB, the SQLite-backed Durable Object value limit. Because the outline still grows with every turn, the Edge leaves it out of the stored cache record and folds it from the log when a session loads (see [Session Projection Cache](Session-Projection-Cache)). Edge's custom `agentPreset` projection declares `stateVersion: 1` for cache invalidation.

### **Transport Bridge** WebSocket projection push
Upstream clients read projections from in-process memory. Edge captures changes via `sessionProjections.onChanged()` and delivers them as `session/projection` WebSocket frames. The bridge buffers entries synchronously at event time and drains them by seq-match in `publishSessionEvent()` after flush — ensuring projections arrive after their backing events are durable.

`sessionListMetadata` is the sole exception: it uses a dedicated push with its own fold logic in `publishSessionEvent()`, because its computation depends on Edge-specific session-list metadata not managed by the registry.

### **Transport Bridge** Initial baseline
`session.history` and `session.list` include projection values in their responses. For live sessions, Edge reads `projectionSnapshot()`. For cold sessions, it calls `projectionCachedSnapshot()` using the v0.1.2 two-argument signature `cachedSnapshot(header, inheritedEventCount)` (synchronous domain read from the cache service).

## What Edge Did NOT Change

 - Projection unit contract (synchronous `apply`, plain JSON state, reference identity)
 - Registry drive mechanism (`session/event` subscription)
 - Cache write timing (throttled write-behind), lifecycle cleanup, cold-snapshot restoration
 - Snapshot/checkpoint/restore API semantics
 - `hydratePrepared()` / `coldSnapshot()` — used internally by the upstream service during session lifecycle; Edge does not call these directly

## Performance Characteristics

### Per-event drive cost
`drive()` iterates all registered units (currently: goal, title, sessionListMetadata) and calls each unit's `apply()`. Each apply is a constant-time last-wins fold. The `onChanged` callback fires only when a value's reference changes (identity check), so non-affecting events produce zero downstream work.

### Push timing
Projection frames are captured synchronously at event time (correct value + correct seq) and drained after the event's flush completes (durable delivery guarantee). The buffer is filtered by `entry.seq <= event.seq` to prevent later-seq projections from arriving before their events.

### Cold-session reads

| Path | Cost | Used By |
|---|---|---|
| `projectionSnapshot()` | O(1) — memory read | Live sessions |
| `projectionCachedSnapshot()` | O(1) — synchronous domain read | Cold session list + history |
| `coldSnapshot()` | O(events) — synchronous refold (caller supplies events) | History when cache misses |

 

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| SessionProjectionRegistry | **Reuse** | One `ctx.plugin()` call |
| SessionProjectionCache | **Reuse** | One `ctx.plugin()` call |
| WebSocket projection push | **Bridge** | `onChanged` → buffer → seq-matched drain |
| Initial baseline merge | **Bridge** | `summaryProjections()` merges cache values |

 

> 
 **Key observation**: The projection system is the connective tissue between upstream business plugins and the Edge transport layer. Upstream plugins register units and compute values; Edge only adds the network delivery channel. The computation engine and persistence cache are fully upstream.
