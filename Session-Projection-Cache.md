# Session Projection Cache
Edge adaptation of the upstream durable projection checkpoint system.

Historical upstream reference (0.2.1-rc.4): [Session Projection Cache documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/packages/session/session-projection-cache/README.md)

## What Upstream Provides

The projection cache persists per-session projection checkpoints so that history lists, statistics, and goal snapshots can read cached values without loading each session's full event log. It is a companion to the [projection registry](Session-Projection) — the registry drives live computation, the cache stores durable snapshots for cold reads.

Key capabilities:
- **Write-behind checkpointing** — mandatory writes at session creation, `turn/end`, and disposal; throttled writes between them controlled by `writeEveryEvents` and `writeIntervalMs`.
- **Zero-I/O listing reads** — `cachedSnapshot()` synchronously reads from the storage domain's in-memory tables. No event-log access needed.
- **Cold-snapshot refold** — `coldSnapshot()` accepts a complete ordered log, skips the checkpointed prefix while folding, and refreshes the cache row. Reduces restart work for long sessions.
- **Version-stamped records** — each record carries `formatVersion`, `createdAt`, `cwd`, `isSeeded`, and `inheritedEventCount` for lifecycle identity matching. Stale or incompatible records are discarded or backed up, never served.

The cache stores one JSON document per session through the `session_projcache` storage domain. It depends on the storage stack (`ctx.storageDomain`) but does **not** depend on session persistence — it never reads the session log itself.

## What Edge Changed

### **Direct Reuse** Plugin installation
`SessionProjectionCache` is installed as a standard cordis plugin with Edge-tuned throttle values:

```typescript
await this.context.plugin(SessionProjectionCache, {
  writeEveryEvents: 64,
  writeIntervalMs: 10_000,
})
```

The lower `writeEveryEvents` (64 vs upstream's configurable value) reflects DO SQL's bounded storage and the benefit of frequent checkpoints across DO hibernation boundaries — a hibernated DO loses in-memory state, so more frequent checkpoints reduce refold work on wake.

### **Direct Reuse** Storage backend
Cache records persist through the same `DurableObjectStorageBackend` that serves the workspace domain and other storage consumers. The `session_projcache` domain opens a KV unit in DO `ctx.storage` — no separate backend or file I/O needed.

Since 0.27.0 ([#316](https://github.com/pawaca/dsh-edge/pull/316)) the backend leaves the rows that grow with a conversation out of each stored record (`edge-projection-cache.ts`, through the storage backend's `recordBounds`): `contextBreakdown` (one node per message in context, 98 % of a 600-turn session's record), `turnOutline`, and `titleInput` (a full copy of the first prompt). A loaded session folds them from its event log, as upstream's `restore` does for a missing row; the client's context meter reads `contextPressure`, which stays stored. Measured in workerd: a 600-turn session's record drops from 90 KB to 2 KB, cache bytes written over 1,000 turns from 72 MB to 4 MB, and cache bytes loaded per Durable Object start from 306 KB to 12 KB, with no measurable change in first-turn latency up to 600 turns.

### **Bridge** Cold-session listing
`projectionCachedSnapshot()` in `session-store.ts` wraps the cache's `cachedSnapshot()` call for Edge's API layer. When listing sessions or reading history for a cold session, the API proxy tries the live projection snapshot first, then falls back to the cached snapshot:

```
projectionSnapshot(id)        → live session in memory
projectionCachedSnapshot(id)  → durable cache row (zero I/O)
```

This two-tier lookup appears in `edge-api.ts` for both `session.history` and `session.list` responses.

Until 0.27.0 every cold lookup missed: the wrapper passed a header without `formatVersion`, and upstream matches a record by the header's lifecycle identity. Since [#315](https://github.com/pawaca/dsh-edge/pull/315) it passes the stored header, so a session not loaded since a restart lists its cached stats, goal, todos, and model selection.

## What Edge Did NOT Change

- Cache write timing (mandatory at creation, turn/end, disposal; throttled between)
- Version-stamped record identity matching
- Schema validation on read (incompatible rows discarded)
- Fail-soft write semantics (write failure logs a warning, next write self-heals)
- Domain data table layout (`session_projcache` with per-session documents)
- Cold-snapshot fold semantics (skip checkpointed prefix, fold remaining events)

## Performance Characteristics

### Write cadence
With `writeEveryEvents: 64` and `writeIntervalMs: 10_000`, a typical turn producing ~50 events writes one checkpoint at `turn/end` (mandatory) and possibly one mid-turn throttled write for longer turns. Each write is one `putRecord` through the storage domain — a single DO `ctx.storage.put()` call.

### DO hibernation recovery
When a DO wakes from hibernation, the in-memory projection state is gone. The cache provides the last durable checkpoint; the registry refolds only the events committed after that checkpoint's `asOfSeq`. With 64-event checkpoints, a session with 1,000 events refolds at most 64 events instead of the full log.

### Listing cost
`cachedSnapshot()` is synchronous and reads from the domain's in-memory table — zero SQL queries, zero event-log access. This makes session-list rendering O(page size) regardless of per-session log length.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| SessionProjectionCache plugin | **Reuse** | One `ctx.plugin()` call with config |
| Storage backend | **Reuse** | DurableObjectStorageBackend (shared) |
| Listing fallback | **Bridge** | `projectionCachedSnapshot()` wrapper, with the stored header (0.27.0) |
| Record bounds | **Edge-owned** (0.27.0) | Growing rows left out of the stored record and refolded on load |

> **Key observation**: The projection cache is fully upstream code backed by the shared DO storage backend. Edge contributes the plugin configuration (throttle values tuned for DO hibernation), a thin wrapper for the API layer's two-tier snapshot lookup, and, since 0.27.0, bounds that keep rows growing with the conversation out of the stored record.
