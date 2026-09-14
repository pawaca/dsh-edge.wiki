# Session Persistence
Edge adaptation of the upstream session event persistence backend.

Upstream reference: [Session Persistence](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/persistence)

## What Upstream Provides

Upstream persists session events through a handle-based API. Five service methods address stored sessions:

```text
create(header)       → SessionHandle (write)   // store new, take write ownership
open(id, 'write')    → SessionHandle (write)   // claim single-writer ownership
open(id, 'read')     → SessionHandle (read)    // observe without ownership
stat(id)             → snapshot                 // header + revision without a log read
list()               → snapshots[]             // one snapshot per visible stored session
flush()                                        // backend-wide durability barrier
```

All reads and writes flow through `SessionHandle` — there are no id-addressed append or load methods. A handle provides `read(offset?, length?)`, `append(events)`, `flush()`, and `close()`. Single-writer ownership is enforced per backend instance: a second write open rejects with `SessionAlreadyOwnedError`, mutations on a read handle reject with `SessionReadOnlyError`, and operations on a closed handle reject with `SessionHandleClosedError`.

The live write path routes published session events by id to the active write handle via `session/event`, `session/flush`, and `session/disposed` listeners. A completed `flush` is the durability barrier. Crash recovery preserves durably-appended events and truncates only the torn tail of a never-acknowledged append.

Historical session formats are migrated through a static format catalog (`dsh-session-format-catalog`). The current format version is V3.

## What Edge Changed

### **Replacement** SessionHandle over DO SQL
`DurableObjectSessionPersistence` extends the abstract `SessionPersistence` service and implements the `SessionHandle` contract using five Durable Object SQL tables:

| Table | Purpose |
|---|---|
| `dsh_session_persistence_state` | Schema version tracking |
| `dsh_sessions` | Session headers (id, cwd, version, parent, origin, incarnation, revision) |
| `dsh_session_events` | Event log (session_id, seq, type, time, data as JSON text) |
| `dsh_edge_blank_sessions` | Pre-published blank sessions awaiting first prompt |
| `dsh_session_summaries` | Materialized session-list metadata |

Each `DurableObjectSessionHandle` implements the upstream `SessionHandle` interface:

- **`read(offset?, length?)`** returns `{ eventState: 'detached', events }` — events are always detached (decoded fresh from SQL rows per read).
- **`append(events)`** delegates to `appendBatch()` which runs chunk packing, inserts storage records, increments revision, and updates the materialized summary — all inside `storage.transactionSync()`.
- **`flush()`** drains the live buffer and materializes blank sessions.
- **`close()`** drains pending events, abandons unmaterialized sessions, and releases write ownership.

Write ownership is tracked via `activeWriteOwners: Set<SessionId>`. The live write path routes events through `enqueueLive()` on the handle, with `drainAndFlush()` on `session/flush` and `close()` on `session/disposed`.

### **Replacement** Chunk packing (Edge-owned module)
Consecutive `assistant/chunk` events are compressed into single storage rows via `packChunkRuns()` and expanded back via `decodeStorageRecord()`. Both functions live in `chunk-rows.ts` — an Edge-owned module adapted from upstream code that was removed from the public API in 0.1.5. Packed row types: `text-chunks`, `reasoning-chunks`, `tool-call-chunks`. Minimum run length: 3 consecutive deltas of the same kind. Reduces DO SQL row count by 5–10× for long sessions.

### **Replacement** Format migration
`migrateSession()` converts stored sessions from older formats (V0, V1, V2) to V3 using the upstream `sessionFormatCatalog`. It reads all event rows, feeds them through the catalog's restore pipeline, then atomically replaces the session's events and updates the header version. V0 sessions require a special `reorderV0SurfaceEvents()` pass before migration.

### **Replacement** Materialized summaries
`dsh_session_summaries` stores precomputed session-list metadata (updated_at, last_prompt_at, last_seq, blank, title). Updated atomically inside `appendBatch()`'s transaction via `updateSummaryFromBatch()`. List operations read via `SESSION_SUMMARY_MATERIALIZED` — a single JOIN, no subqueries. The subquery-based `SESSION_SUMMARY_SELECT` exists only inside `recomputeSummary()` for boot-time stale-row repair.

### **Addition** Torn-tail repair
`repairTornTail()` detects and truncates incomplete event data at the end of a session log. Write handles invoke this on the first full read (`read(0)`) to ensure resumed sessions start from a clean prefix. Only committed events (before the last `turn/end`) are preserved; torn uncommitted tails are deleted.

## What Edge Did NOT Change

- SessionHandle interface contract (read/append/flush/close semantics)
- Event format, sequence numbering, and append-only guarantee
- Single-writer ownership model and error types
- Flush as the durability barrier
- Session fork and seed mechanics (via `inheritedEventCount` on create)
- Format version gating (`assertVersion`, `validateStoredEvents`)

## Performance Characteristics

### Write path
`appendBatch()` runs inside `storage.transactionSync()`: packs chunk runs, inserts storage records, increments revision, updates materialized summary, acknowledges main-queue inputs, persists schedule changes — all atomic. A typical turn with 50 events produces ~10 storage rows after chunk packing.

### Read path — session list
`SESSION_SUMMARY_MATERIALIZED` is a `SELECT ... FROM dsh_sessions JOIN dsh_session_summaries` with pagination by `updated_at DESC`. No event-table access. O(page size).

### Read path — history pages
`readHistoryPage()` uses a boundary query to find message-producing surface events, then loads only the needed event window. Bounded by `EDGE_HISTORY_PAGE_LIMITS` (max 65,536 events, 8 MiB stored bytes, 50 messages per page). Packed rows are decoded on read.

### Boot-time repair
`syncSummaries()` runs once per DO activation. Detects sessions where the summary revision doesn't match the session revision and recomputes them. Bounded by stale session count (typically zero after normal shutdown).

### Format migration
`migrateSession()` runs on first `open()` of a session with a non-current format version. Reads all events, transforms through the format catalog, and atomically replaces. One-time cost per legacy session; subsequent opens skip migration.

## Architecture Summary

| Component | Category | Upstream Equivalent |
|---|---|---|
| DurableObjectSessionPersistence | **Replace** | JSONL file backend |
| DurableObjectSessionHandle | **Replace** | JSONL file handle |
| Chunk packing (`chunk-rows.ts`) | **Replace** | Not needed (file I/O has no row limit) |
| Format migration | **Reuse** | `sessionFormatCatalog` (upstream, used as-is) |
| Materialized summaries | **Replace** | In-memory scan (not needed upstream) |
| Torn-tail repair | **Replace** | JSONL truncation repair |

> **Key observation**: Session persistence is the largest Edge-owned replacement — ~1,500 lines of DO SQL code plus ~260 lines of chunk packing. It implements the upstream `SessionHandle` contract faithfully, including single-writer ownership, format migration through the upstream catalog, and the live-event routing pattern. All optimizations (chunk packing, materialized summaries) are invisible to upstream plugins — they see the same handle-based read/append/flush/close contract.
