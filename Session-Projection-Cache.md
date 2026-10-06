# Session Projection Cache
Edge adaptation of the upstream durable projection checkpoint system.

Upstream reference: [Session Projection Cache documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/packages/session/session-projection-cache/README.md)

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

### **Bridge** Cold-session listing
`projectionCachedSnapshot()` in `session-store.ts` wraps the cache's `cachedSnapshot()` call for Edge's API layer. When listing sessions or reading history for a cold session, the API proxy tries the live projection snapshot first, then falls back to the cached snapshot:

```
projectionSnapshot(id)        → live session in memory
projectionCachedSnapshot(id)  → durable cache row (zero I/O)
```

This two-tier lookup appears in `edge-api.ts` for both `session.history` and `session.list` responses.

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
| Listing fallback | **Bridge** | `projectionCachedSnapshot()` wrapper |

> **Key observation**: The projection cache is fully upstream code backed by the shared DO storage backend. Edge's only contribution is the plugin configuration (throttle values tuned for DO hibernation) and a thin wrapper for the API layer's two-tier snapshot lookup.
