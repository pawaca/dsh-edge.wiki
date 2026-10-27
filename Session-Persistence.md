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

Historical session formats are migrated through a static format catalog (`dsh-session-format-catalog`). Since upstream 0.2.0 the current format version is V4 (see [Session Format](Session-Format)).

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
`migrateStoredSessions()` converts every stored session in an older format (V0–V3) to V4 when the Durable Object starts, using the upstream catalog. Each parent's restore receives its subagent children's catalog evidence, read from DO SQL before any write. All sessions are first restored without writing (preflight); the writes then commit in one transaction with the summary repair. Only rows that differ from the stored ones are rewritten, unless rebuilding the event table costs fewer writes (0.19.0, [#244](https://github.com/pawaca/dsh-edge/pull/244)). V0 sessions require a special `reorderV0SurfaceEvents()` pass before migration. See [Session Format](Session-Format) for the steps and measured cost.

**Migration size limit (0.31.0).** Upstream's `SessionFormatRestore` only returns the converted log from `finish()`, so a migration holds about four times its stored event data in memory (measured under a 128 MiB heap: 22 MiB migrated, 26 MiB ran out). Since 0.31.0 ([#387](https://github.com/pawaca/dsh-edge/pull/387), closes [#371](https://github.com/pawaca/dsh-edge/issues/371)) the rules for a legacy session with more than 8 MiB of stored event data are:
- **Measured first:** the size comes from one SQLite aggregate, before anything is decoded.
- **Skipped at startup:** the session is left out of the startup migration with a warning in the Worker log, so it no longer fails every start; the other sessions migrate as before.
- **Never decoded:** any decode of its log refuses it with `SessionFormatUnsupportedError`.
- **Treated as absent:** the summary join excludes it before any `LIMIT`, so it is unlisted, list pages stay full, and reads by id answer not found.
- **No rebuild:** the event-table rebuild is ruled out while a session is skipped, so its rows are never dropped.
- **Kept:** its header and events stay unchanged in the Durable Object.

### **Replacement** Materialized summaries
`dsh_session_summaries` stores precomputed session-list metadata (updated_at, last_prompt_at, last_seq, blank, title, and since 0.30.0 event_types). Updated atomically inside `appendBatch()`'s transaction via `updateSummaryFromBatch()`. List operations read via `SESSION_SUMMARY_MATERIALIZED` — a single JOIN, no subqueries. The subquery-based `SESSION_SUMMARY_SELECT` exists only inside `recomputeSummary()` for boot-time stale-row repair.

### **Replacement** Storage contract checks (0.30.0)
Since 0.30.0 ([#378](https://github.com/pawaca/dsh-edge/pull/378), closes [#350](https://github.com/pawaca/dsh-edge/issues/350)) the backend enforces upstream's storage contract with upstream's own checks:

- **Reads.** A read runs `validateStoredEvents`, so an event type this build does not know (for example after a rollback) is refused rather than replayed, unless its writer marked it ignorable.
- **Write open.** A write open refuses the same unknown types and then releases its ownership. To avoid scanning the log, each append records the batch's non-ignorable event types in the session's `dsh_session_summaries` row (the `event_types` column), which it already reads and writes, so the open reads one row. A session stored by an earlier release, or repaired or migrated since, has no recorded types; it is scanned once at its next write open and its types recorded.
- **Appends.** An append stores upstream's lossless-JSON snapshot of the batch it checked (`materializeAppendBatch`), and only when the batch continues the stored log (`assertContiguous` against the summary's cursor).
- **Bounded reads.** `read(offset, length)` pushes its length into SQL as a `LIMIT`, so it reads only its rows; an unparsable row in its range is reported as corruption.

Two pre-existing differences remain, tracked in [#379](https://github.com/pawaca/dsh-edge/issues/379): a created session's header row is written at create rather than at its first append or flush, and an empty created session is kept as a retained blank, so a flush does not make it durable.

### **Addition** Torn-tail repair
`repairTornTail()` detects and truncates incomplete event data at the end of a session log. Write handles invoke this on the first full read (`read(0)`) to ensure resumed sessions start from a clean prefix. Only committed events (before the last `turn/end`) are preserved; torn uncommitted tails are deleted.

### **Replacement** Session log export (0.27.0)
The session header's "Download session log" item and `/export` call `GET`/`HEAD /api/session.export`. 0.27.0 mounts upstream's `dsh-session-log-export` for its command and route ([#318](https://github.com/pawaca/dsh-edge/pull/318)), but serves the download with an Edge-owned exporter (`edge-session-log-export.ts`, [#328](https://github.com/pawaca/dsh-edge/pull/328)). Upstream reads a whole log into memory and joins it into one string, several times the stored size, which a 128 MB Durable Object cannot afford for a long session. The package's browser half, which holds the header item and the `/export` download, stayed excluded from the Web assembly in 0.27.0 and joined it in 0.27.2 ([#332](https://github.com/pawaca/dsh-edge/pull/332)); in 0.27.0 the export was reachable only through the API. The Edge exporter:

  - reads the log in pages (`exportEventPages`: at most 256 rows or 256 KiB of event text per page) and writes each page into the ZIP with fflate before reading the next, with backpressure on the response, so memory follows the page size rather than the log. Measured in Node on a 21.6 MiB log: about 2.3 MiB of live heap against upstream's 31 MiB;
  - keeps upstream's archive layout (`SESSION_LOG_FILENAME`, header, attachments, and subagent sessions in lineage order); a test exports the same session with both exporters and compares them entry by entry. Since 0.28.0 the attachments include uploaded files, read back in VFS chunks with their length and digest verified (see [Attachment](Attachment));
  - pins the export to the rows committed when it starts. A torn tail after the last `turn/end` is left out, and a row rewritten during the export (a concurrent resume repairing that tail) fails the download instead of mixing turns;
  - answers 404 or 500 before sending any byte, and `HEAD` checks only that the session exists.

Cost, measured in workerd: about 1.06 rows read per event and no writes. The 4 MiB limit and the `dsh_session_event_bytes` table of the unreleased #318 are gone (the table is dropped on start where it exists).

## What Edge Did NOT Change

- SessionHandle interface contract (read/append/flush/close semantics)
- Event format, sequence numbering, and append-only guarantee
- Single-writer ownership model and error types
- Flush as the durability barrier
- Session fork and seed mechanics (via `inheritedEventCount` on create)
- Format version gating (`assertVersion`, `validateStoredEvents`), and since 0.30.0 the contiguity and lossless-JSON append checks

## Performance Characteristics

### Write path
`appendBatch()` runs inside `storage.transactionSync()`: packs chunk runs, inserts storage records, increments revision, updates materialized summary, acknowledges main-queue inputs — all atomic. Since 0.19.0 reminders no longer live in session events: the Edge schedule service keeps them in `dsh_schedule_tasks` (see [Schedule](Schedule)). A typical turn with 50 events produces ~10 storage rows after chunk packing.

### Write open (0.30.0)
A write open checks the stored vocabulary from the one `event_types` value in the session's summary row. The column is added on start; a session without recorded types is scanned once at its next write open. Measured with `row-cost.probe.mjs` against 0.29.0, plain turns write the same rows, and a cold resume reads 615 rows against 604, the startup check for the new column.

### Read path — session list
`SESSION_SUMMARY_MATERIALIZED` is a `SELECT ... FROM dsh_sessions JOIN dsh_session_summaries` with pagination by `updated_at DESC`. No event-table access. O(page size).

### Read path — history pages
`readHistoryPage()` uses a boundary query to find message-producing surface events, then loads only the needed event window. Bounded by `EDGE_HISTORY_PAGE_LIMITS` (max 65,536 events, 8 MiB stored bytes, 50 messages per page). Packed rows are decoded on read.

### Boot-time repair
`syncSummaries()` runs once per DO activation, in the same transaction as the startup format migration. Detects sessions where the summary revision doesn't match the session revision and recomputes them. Bounded by stale session count (typically zero after normal shutdown).

### Format migration
`migrateStoredSessions()` runs at startup while any stored session is in an older format, and writes only the rows the new format changes. On the state the published 0.18.0 creates (10 sessions, 609 event rows) the 0.19.0 migration wrote 55 rows and read about 2,900, in 38–40 ms warm; a second start writes nothing. `open()` still migrates a session found in an older format, as a fallback. One-time cost; afterwards the format check is a header comparison.

## Architecture Summary

| Component | Category | Upstream Equivalent |
|---|---|---|
| DurableObjectSessionPersistence | **Replace** | JSONL file backend |
| DurableObjectSessionHandle | **Replace** | JSONL file handle |
| Chunk packing (`chunk-rows.ts`) | **Replace** | Not needed (file I/O has no row limit) |
| Format migration | **Reuse** | Upstream format catalog, used as-is; Edge supplies child evidence and row-level writes |
| Materialized summaries | **Replace** | In-memory scan (not needed upstream) |
| Torn-tail repair | **Replace** | JSONL truncation repair |
| Session log export | **Replace** (0.27.0) | Upstream `streamSessionLogZip`, which reads the whole log into memory |

> **Key observation**: Session persistence is the largest Edge-owned replacement — ~1,500 lines of DO SQL code plus ~260 lines of chunk packing. It implements the upstream `SessionHandle` contract faithfully, including single-writer ownership, format migration through the upstream catalog, and the live-event routing pattern. All optimizations (chunk packing, materialized summaries) are invisible to upstream plugins — they see the same handle-based read/append/flush/close contract.
