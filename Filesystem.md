# Filesystem

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

0.35.0 adds `patchText`, `deleteFile` and `moveFile` provider methods and deletion tracking. Patch/move text is capped at 2 MiB. The `apply_patch` tool remains disabled; `fs-observation-policy` remains enabled, unlike the upstream default. These are provider interfaces, not additional enabled model tools.

Edge adaptation of the upstream file operations subsystem.

Upstream reference: [Filesystem](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/filesystem)

## What Upstream Provides

The filesystem subsystem gives the model safe, guarded file operations through four packages:

  - **dsh-fs** — abstract `FileSystem` service (`ctx.fs`) defining `resolve`, `stat`, `lstat`, `readText`, `streamText`, `readBytes`, `readByteRange`, `writeText`, `editText`, `listDir`.
  - **dsh-fs-local** — local disk backend using `node:fs`.
  - **dsh-tool-fs** — registers four model-facing tools: `read`, `write`, `edit`, `read_image`.
  - **dsh-sandbox** — enforces writable-root policies and path canonicalization.

Write guards (`createIfAbsent`, `replaceIfVersion`) prevent stale overwrites. Edit is atomic literal-replacement with match validation. Error codes (`FS_STALE_VERSION`, `FS_NOT_FOUND`, `FS_IO_ERROR`, etc.) are stable and programmatic.

## What Edge Changed

### Replacement EdgeFileSystem → Cloudflare Computer VFS

`EdgeFileSystem` (526 lines) extends the upstream abstract `FileSystem` class. Every method delegates to the Cloudflare Computer VFS API (`vfs.readFile`, `vfs.writeFile`, `vfs.stat`, `vfs.mkdir`, `vfs.readdir`). Key adaptations:

  - **AsyncLocalStorage** for turn-scoped VFS bindings — each active turn gets its own `{vfs, cwd}` pair via `runInScope()`, so concurrent sessions on the same DO never cross-contaminate.
  - **readText calls stat after read** to get the real `mtime:size` version token, matching upstream's freshness guard contract.
  - **streamText uses real chunked streaming** — `openReadStream()` acquires a `ReadableStreamDefaultReader` from the VFS byte stream, decodes chunks through a `TextDecoder('utf-8', { fatal: true })`, normalizes `\r\n` / `\r` line endings, and yields text as chunks arrive. NUL bytes trigger `FS_NOT_TEXT`. A pending-CR state machine correctly handles chunk boundaries that split `\r\n` pairs. Failed reads close the reader with error preservation so the original cause is not masked by cleanup failures.
  - **readBytes and readByteRange** read raw binary from the VFS byte stream. `readBytes` enforces a `maxBytes` cap and rejects with `FS_TOO_LARGE` when exceeded. `readByteRange` skips an `offset` prefix and collects up to `length` bytes — used by the workspace-files controller for bounded file previews.
  - **writeText creates parent directories** via `vfs.mkdir(parentDir, { recursive: true })` before writing, since VFS paths may not exist yet.
  - **stat/lstat return undefined for ENOENT**; other errors propagate as `FS_IO_ERROR`.

### Uploaded files (0.28.0)

Since 0.28.0 ([#356](https://github.com/pawaca/dsh-edge/pull/356)) uploaded files are stored in the VFS at `/.dsh/attachments/v1/files/<prefix>/<digest>/<name>`, and upstream `dsh-client-file-upload` is mounted as `EdgeFileUploads` in place of the former `EdgeFileUploadsStub` (see [Attachment](Attachment)). `EdgeFileSystem` serves two hooks for them:

  - **`processPathFromHostPath`** returns a stored file's path unchanged, so the path upstream tells the model is the path `read` and `grep` open. Other host paths have no process-visible form.
  - **Read-only guard.** `writeText` and `editText` refuse any path under `/.dsh/attachments` with `FS_PERMISSION_DENIED`, so the model copies a file elsewhere before changing it. The lightweight shell bypasses the provider and can still change these files; the store's length and digest check on read (`ATTACHMENT_CORRUPT`) then catches the changed copy, for example in the session log download.

### Direct Reuse ToolFs

`dsh-tool-fs` installed as-is. The four model tools (read, write, edit, read_image) use `ctx.fs` which resolves to `EdgeFileSystem`. Tool schemas, guard logic, diff output formatting, and line-number display are upstream.

### dsh-sandbox (no patch)

Earlier releases patched `dsh-sandbox` to remove its `node:fs` and `node:os` imports. The patch was dropped in [#125](https://github.com/pawaca/dsh-edge/pull/125): the package now loads unmodified, no `ctx.sandbox` service is installed, and `EdgeFileSystem` never calls `canonicalPath()` or `writableRoots()`. See [Sandbox](Sandbox).

### Direct Reuse observation policy (0.20.0)

Since 0.20.0 ([#263](https://github.com/pawaca/dsh-edge/pull/263)) Edge mounts upstream `dsh-fs-observation-policy` unmodified. `edit`, and `write` over an existing file, are refused until the session has read that file, and refused as stale when the file changed after the read (for example through `bash` or the Linux container). `EdgeFileSystem` serves the guards the policy requests: a write or edit of one file runs one at a time under a per-target lock, as upstream's `LocalFileSystem` does, and waits for a later millisecond than the file's mtime, so two same-size writes in one millisecond still get different versions. Shell and container writes do not take that lock, as in upstream; one that finished before a guarded write is caught, one that lands during it is not.

### Replacement glob and grep (0.21.0)

Upstream's `dsh-tool-fs-search` needs the ripgrep binary through `ctx.subprocess`. `src/edge-fs-search.ts` ([#270](https://github.com/pawaca/dsh-edge/pull/270)) keeps its tool contracts and runs the search over the VFS (see [Tools](Tools)):

  - **Walk.** One `readdir` per directory, which also returns each file's size and mtime, so `glob` sorts oldest-first like ripgrep's `--sort=modified` without a `stat` per file. VCS directories (`.git` and the others upstream excludes) are skipped; `grep` also skips hidden entries, as ripgrep does.
  - **Ignore files (0.29.0).** Since [#366](https://github.com/pawaca/dsh-edge/pull/366) `grep` applies `.rgignore`, `.ignore`, and (inside a git repository) `.gitignore` files with ripgrep's precedence and does not enter an ignored directory, so a large ignored `node_modules` costs one entry. As ripgrep's `--glob`, a file an `include` matches is searched even when ignored or hidden. `glob` keeps upstream's `--no-ignore --hidden` and lists ignored files. Differences from ripgrep, kept as documented limits: ignore globs match `?` and classes by character rather than by byte; global gitignore files and `.git/info/exclude` are not read; an ignore file over 256 KiB is not applied; one search compiles at most 5,000 ignore matchers (taken in walk order) and tests them at most 5,000,000 times, past which it fails like a walk past its entry cap.
  - **Globs.** `minimatch` with ripgrep's rules: a pattern with no `/` matches the basename at any depth, no extglobs, and syntax ripgrep 15 rejects (an unclosed `[` or `{`, a reversed range, a dangling `\`) fails as `SEARCH_INVALID_PATTERN`.
  - **Regex.** `re2js`, the linear-time RE2 engine `just-bash` already ships, so a pathological pattern cannot stall the Durable Object.
  - **Caps.** A search lists at most 20,000 entries; `grep` reads a file as a stream and stops past 4 MiB or a NUL byte, and keeps at most 20,000 matching lines or 20 MB of their text. Every cap is enforced while the work happens, and cancellation (the 30-second tool timeout) is checked around each listing and each read.

### Patch: path lookups on a cold cache (0.21.0)

Computer's VFS resolves a path with a recursive SQL query, and keeps up to 8,192 resolved paths in memory. In `@cloudflare/computer` 0.3.1 and still in 0.7.0 the query's join order let SQLite look up directory entries by parent only, so with the cache cold (a new or evicted Durable Object) each path level read every entry of its directory. Since 0.21.0 ([#274](https://github.com/pawaca/dsh-edge/pull/274)) Edge retains a one-query patch (`CROSS JOIN`) so the lookup uses the full `(parent_inode, name)` key. On a cold cache, searching the contents of 1,000 files dropped from 491,163 rows read to 41,637, and listing them from 10,175 to 2,654; results are unchanged. `tests/vfs-resolve-plan.spec.ts` fails when the published library no longer needs the patch.

## What Edge Did NOT Change

  - Tool definitions and parameter schemas (read/write/edit/read_image)
  - Write guard semantics (createIfAbsent, replaceIfVersion)
  - Edit atomicity and match validation
  - Error codes and their stable classification
  - Observation policy events (fs/write-intent, fs/edit-intent, fs/observed)

## Performance Characteristics

### VFS I/O

All file operations go through Cloudflare Computer's VFS, which is a SQLite-backed virtual filesystem scoped to the workspace. Reads and writes are fast (no disk I/O in the traditional sense) but bounded by the DO's storage limits. Large files may hit VFS memory limits before the upstream `FS_TOO_LARGE` byte cap.

### Deleted bytes are not reclaimed

`@cloudflare/computer` never deletes content blobs (`vfs_blobs` / `vfs_blob_bytes`), in 0.3.1 and still in 0.7.0: a deleted or overwritten file loses its chunk links, but its bytes stay stored. Measured on a 1 MiB file: deleting it dropped its chunk links from 2 to 0, and the blob bytes stayed at 1,048,576.

Since 0.31.0 ([#386](https://github.com/pawaca/dsh-edge/pull/386), closes [#358](https://github.com/pawaca/dsh-edge/issues/358)) the Edge reclaims them in the daily spill sweep (`src/edge-vfs-reclaim.ts`):
- **What it deletes:** blobs that no `vfs_chunks` row references and whose `last_seen` is more than a day old. A streamed write stages chunks before it links them, and a container pull stages content before it applies its entries; every stage refreshes `last_seen`.
- **When:** one page per sweep, skipped while the Linux container is running, since a pull may sit between finding a blob and linking it.
- **Bounds:** a page reads at most 1,000 blobs in hash order and deletes at most 200, and the next sweep continues after the last blob read. Each reference check is one seek on the covering `vfs_chunks_by_hash` index that stops at the first match, so a page reads at most about 2,000 rows.
- **Version pin:** it runs only on VFS schema version 10. `tests/edge-vfs-reclaim.spec.ts` pins what it assumes about the installed Computer (the schema version, that Computer never deletes blobs itself, that every blob write refreshes `last_seen`, and that only `vfs_chunks` references blobs), so a Computer upgrade that changes any of it fails CI.
- **Measured:** `tests/vfs-reclaim.probe.mjs` runs it in the Workers runtime, in both Direct and Isolated modes. A deleted file's 938,890 bytes are freed, and a kept file reads back whole.

Computer 0.7.0 also moves the VFS schema from version 8 to 10 on first open (`vfs_changes.prior`, `_vfs_mounts.version`). 0.30 refuses version 10, so an instance rolled back from 0.31 cannot read its workspace.

### Streaming vs buffered reads

`streamText` now yields text in chunks as they arrive from the VFS `ReadableStream`, instead of buffering the entire file first. This reduces peak memory usage for large text files and matches the upstream contract's streaming semantics. The UTF-8 decoder operates in streaming mode (`{ stream: true }`) to handle multi-byte characters that span chunk boundaries. Line-ending normalization handles `\r` at chunk boundaries via a one-character pending state.

### readByteRange for file previews

The workspace-files controller uses `readByteRange` to serve bounded file previews in the browser sidebar. The implementation skips bytes before `offset` without buffering them, then collects up to `length` bytes. This avoids loading entire large files into memory for preview rendering.

### AsyncLocalStorage overhead

`AsyncLocalStorage.run()` is a V8 native with negligible overhead per call — well under 1 microsecond. It's invoked once per turn (in `runInScope()`), not per file operation. Within a turn, `getStore()` is a single context lookup.

### Concurrent session safety

Each turn's VFS binding is scoped via `AsyncLocalStorage`, so two sessions sharing the same DO can run file operations concurrently without cross-contamination. Previously a global `activeBinding` variable was used, which caused wrong-VFS bugs under interleaved async turns — replaced in 0.7.0-alpha.1.

### Version token accuracy

`readText` calls `vfs.stat()` after reading the file to get the real `mtime:size` pair. This ensures the version token matches the actual file state, preventing false `FS_STALE_VERSION` errors on subsequent edits. The extra stat call adds one VFS round-trip per read.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| EdgeFileSystem | Replace | 526 lines — VFS delegation + streaming + AsyncLocalStorage |
| Uploaded-file hooks | Extension | `processPathFromHostPath` and the `/.dsh/attachments` write guard (0.28.0) |
| ToolFs (read/write/edit/read_image) | Reuse | One `ctx.plugin()` call |
| dsh-sandbox | Reuse | Unpatched since #125; not called by EdgeFileSystem |
| dsh-fs-observation-policy | Reuse | One `ctx.plugin()` call; per-target write lock in EdgeFileSystem (0.20.0) |
| glob, grep | Replace | `edge-fs-search.ts` over the VFS (0.21.0) |
| @cloudflare/computer path query | Patch | One query, `CROSS JOIN` (0.21.0) |

> **Key observation**: EdgeFileSystem is a textbook capability-seam replacement — upstream defines the abstract `FileSystem` class, Edge provides the platform-specific backend. The 0.15.0-alpha.1 upgrade brought real chunked streaming (`streamText`) and binary reads (`readBytes`, `readByteRange`) to close the gap with upstream's contract. The tool layer and guard logic run entirely upstream code.
