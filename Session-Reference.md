# Session Reference
Upstream cross-session and file reference system — implemented in Edge since 0.11.0.

Upstream reference: [Session Reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session-reference)

## What Upstream Provides
The Session Reference enables two capabilities:

 - **File Reference** (`dsh-file-reference`) — an abstract `FileReferenceService` seam for cancellable file discovery within an agent's working directory, returning path-only completion candidates. Powers the `@file` mention syntax in the composer. Upstream's only provider, `dsh-file-reference-local`, walks the native filesystem with `node:fs` into a fuzzy index.
 - **Session Reference** (`dsh-session-reference`) — cross-session context via structured `@session` mentions. `SessionReferenceResolver` lists candidates ranked by working-directory affinity, rewrites canonical `@[label](dsh-session:…)` mentions in an `agent/pre-step` listener, and appends the referenced sessions' snapshot as untrusted context.

Both services expose Typert Remote methods (`fileReferences/list`, `sessionReferenceResolver/candidates`), which the client reaches through `ctx.remote`.

## Edge Status

### Implemented in 0.11.0
[#138](https://github.com/pawaca/dsh-edge/pull/138) (closes [#93](https://github.com/pawaca/dsh-edge/issues/93)):

 - **`dsh-session-reference@0.1.2-rc.1` runs unchanged.** It injects only `sessionQuery`, which `EdgeSessionQuery` already serves. Its TYPERT face is registered so the gateway routes `sessionReferenceResolver/candidates`.
 - **`dsh-file-reference@0.1.2-rc.1` runs unchanged as the seam; the Edge supplies the provider.** `EdgeFileReferenceService` (`edge-file-reference.ts`) extends the upstream abstract service and answered each query from exactly one Computer VFS directory listing until 0.30.0 (see Recursive completion below): the session working directory for a bare fragment, or the directory a trailing slash names. It refuses paths that escape the working directory, hides dot-prefixed entries unless the fragment starts with `.`, ranks by exact/prefix/substring match with directories first, and installs the upstream `FILE_REFERENCE_PROMPT` section so the model reads a mentioned file before claiming to have inspected it.
 - **`withWorkspaceFiles`** (`instance.ts` → `EdgeSessionStoreConfig`) runs one bounded Computer VFS read outside an agent turn, because completion happens before a turn exists and `EdgeFileSystem` has no bound VFS then. The directory picker (0.11.0) reuses the same accessor.
 - **`dsh-client-ui-reference`** left the exclusion list and joined the reviewed boot graph, so the composer's `@` picker is upstream UI.

### Recursive completion (0.30.0)
Since 0.30.0 ([#380](https://github.com/pawaca/dsh-edge/pull/380), closes [#353](https://github.com/pawaca/dsh-edge/issues/353)) `EdgeFileReferenceService` follows upstream's local provider (`dsh-file-reference-local`) over the Computer VFS:

 - **Bare fragment.** A fragment without a `/` fuzzy-ranks a recursive index of the working directory: exact, prefix, and substring names, then path substrings and in-order subsequences, so `rdm` finds `docs/README.md`. Paths under hidden names are skipped unless the query asks for one.
 - **Directory query.** A query with a `/` still lists that one directory, relative to the working directory or, since 0.30.0, absolute inside it. It always reads the directory live.
 - **Excluded directories.** The index skips upstream's excluded names: `.git`, `node_modules`, `dist`, `build`, `out`, `coverage`, `target`, `.next`, `.nuxt`, `.turbo`, `.venv`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.gradle`.
 - **Bounds.** An index holds at most 10,000 entries (upstream: 50,000) and 1,000,000 path characters, because every listing reads Durable Object rows. Sessions in the same working directory share one index, at most 4 working directories' indexes are kept (the least recently queried dropped first), and one index is read at a time.
 - **Staleness.** As upstream's, an index goes stale only after a tool result, in any session, since all sessions share one workspace; the next bare query answers from it while the replacement is read. A file uploaded or written through the owner API is therefore found by a bare query only after the next tool call.

Only the first bare query in a working directory waits for the index, which costs about 3.5 rows read per entry; later queries read about 2 rows. Over a 200-entry tree the first bare query read 741 rows and later ones 2 (15 on 0.29.0).

### User-visible behavior

 - `@` in the composer lists workspace entries; typing `dir/` descends one level. Since 0.30.0 a bare fragment searches the whole working directory (see above); 0.11.0 to 0.29 listed only the working directory itself.
 - `@` also lists other sessions, filterable by title; a mentioned session's snapshot is appended to the model request as untrusted context.
 - Paths outside the working directory (`@../`) produce no candidates.

### Notes
 - Agent-scoped Remotes (`fileReferences/list`, `sessionReferenceResolver/candidates`, like `commands/*` before them) resume a cold session through the upstream `SessionController` and keep it resident until Durable Object eviction; turns still open one agent per turn.
 - The Edge ranker cannot import upstream scoring: it is private to the `node:fs`-bound `WorkspaceFileSearch` in `dsh-file-reference-local`. Since 0.30.0 the Edge ports its ranking and exclusions instead.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| `SessionReferenceResolver` | Reuse | One `ctx.plugin()` call + TYPERT registration |
| `FileReferenceService` seam | Reuse | — |
| `EdgeFileReferenceService` | Bridge | Computer VFS provider (`edge-file-reference.ts`); recursive index since 0.30.0 |
| `withWorkspaceFiles` accessor | Bridge | VFS access outside a turn |
| `dsh-client-ui-reference` | Reuse | Un-excluded in the Web assembly |

## History

Before 0.11.0 neither host package was installed; the "already mounted" client contribution was only the generated Remote client in `dsh-api-remotes`, while the composer UI was explicitly excluded from the assembly.
