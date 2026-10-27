# Spill Storage
Edge adaptation of the upstream tool-output overflow storage.

Upstream reference: [Spill Storage documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/spill)

## What Upstream Provides
Spill storage is an optional capability seam that persists large tool outputs and returns model-facing locators with retrieval guidance. It comprises three packages:

 - **dsh-spill** — service definition: `SpillStore` abstract class with a single `saveText()` method.
 - **dsh-spill-local** — upstream provider: saves to local filesystem.
 - **dsh-spill-policy** — consumer: replaces inline tool results exceeding `maxInlineBytes` with preview excerpts and spill references.

When a tool produces output larger than the policy threshold, `SpillPolicy` calls `ctx.spillStore.saveText()`, stores the full content, and replaces it with a truncated preview + a `retrievalHint` telling the model how to read the spilled file.

## What Edge Changed

### **Replacement** SpillStore → VFS
`EdgeVfsSpillStore` extends the upstream `SpillStore` abstract class. Instead of writing to the local filesystem (`dsh-spill-local`), it writes to the Cloudflare Computer VFS at `/workspace/.spill/{uuid}-{name}_{callId}.txt` (a spill not made by a tool call uses the session id in place of the call id). The random UUID prefix, added in 0.28.0 ([#343](https://github.com/pawaca/dsh-edge/pull/343)) as upstream's provider does, keeps two spills with the same name from replacing each other. The VFS writer is bound per-turn and unbound after the turn completes.

### **Extension** Cleanup of old spills (0.28.0)
Upstream `dsh-spill-local` deletes spills older than its `cleanupPeriodDays` (30) when the process starts. A Durable Object starts after every idle eviction, so since 0.28.0 ([#343](https://github.com/pawaca/dsh-edge/pull/343), closes [#338](https://github.com/pawaca/dsh-edge/issues/338)) the Edge sweeps in the background when the workspace is used, at most once a day:

 - Spills under `/workspace/.spill` older than 30 days (`SPILL_RETENTION_MS`, by mtime) are deleted.
 - One sweep reads one bounded page from a saved cursor: at most 1,000 entries, 200 deletes, and about 1,000 estimated rows written (`SPILL_SWEEP_LIMITS`; one delete is estimated at `spillDeleteRows` = 8 + the file's 512 KiB chunks, as measured in workerd). A larger backlog drains over later sweeps.
 - The next sweep is due a day later once a pass has read to the end of the directory, or an hour later while a pass is unfinished (`nextSpillSweep`). The state is one KV value, `dsh-edge:spill-swept-at` = `{at, cursor, complete}`, written once per sweep.
 - Best effort: a missing directory or a failed delete is skipped, and a failed sweep retries an hour later.

Since 0.31.0 the same daily sweep then frees the bytes that deleted files leave behind, including these spills' ([#386](https://github.com/pawaca/dsh-edge/pull/386), closes [#358](https://github.com/pawaca/dsh-edge/issues/358); see [Filesystem](Filesystem)).

### **Extension** Bash output spills (0.29.0)
Since 0.29.0 ([#369](https://github.com/pawaca/dsh-edge/pull/369)) a bash command whose output passes the Shell card's cap (64,000 bytes per stream by default) streams each whole stream to `/workspace/.spill/bash-<execution>.<stream>.txt` while it runs, as upstream `bash-local` does, instead of handing the output to `SpillPolicy` afterwards. A stream saves at most 16 MiB, past which the file keeps the start and the result says so. These files are swept with the other spills after 30 days. See [Bash](Bash).

### **Direct Reuse** SpillPolicy
`SpillPolicy` is installed as-is with `maxInlineBytes: 32_768`. The policy consumer, retrieval hint generation, and preview truncation are entirely upstream code.

## What Edge Did NOT Change

 - SpillStore interface (`saveText` contract)
 - SpillPolicy threshold and preview behavior
 - SpillRef/SpillLocator structure
 - 30-day retention of old spills
 - Model-facing retrieval hints

## Performance Characteristics

### Write path
`saveText()` performs two VFS operations: `mkdir('/workspace/.spill', { recursive: true })` and `writeFile(path, content)`. Both delegate to the Computer VFS backend. The mkdir is idempotent after the first call per session.

### Cleanup cost
Measured with `row-cost.probe.mjs` against 0.27.2, plain turns write the same rows; the first turn adds one KV write, for the sweep record. Deletes stay within the 1,000-row budget per sweep.

### Spill size
Spill triggers when tool output exceeds 32 KB. Typical spilled outputs are bash command results (large directory listings, build logs, test output). The full content is written to VFS; only a truncated preview enters the event log.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| EdgeVfsSpillStore | **Replace** | ~110 lines (extends SpillStore, writes to VFS, bounded sweep) |
| Sweep scheduling | **Extension** | `sweepSpills()` in `instance.ts`, one KV record |
| SpillPolicy | **Reuse** | One `ctx.plugin()` call |

 

> 
 **Key observation**: Spill storage is a textbook minimal replacement — the upstream abstract class defines the contract, Edge provides a small VFS implementation, and the upstream policy consumer works unchanged. The only addition is a bounded, daily form of upstream's start-up cleanup.
