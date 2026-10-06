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
 - **`dsh-file-reference@0.1.2-rc.1` runs unchanged as the seam; the Edge supplies the provider.** `EdgeFileReferenceService` (`edge-file-reference.ts`) extends the upstream abstract service and answers each query from exactly one Computer VFS directory listing: the session working directory for a bare fragment, or the directory a trailing slash names. It refuses paths that escape the working directory, hides dot-prefixed entries unless the fragment starts with `.`, ranks by exact/prefix/substring match with directories first, and installs the upstream `FILE_REFERENCE_PROMPT` section so the model reads a mentioned file before claiming to have inspected it.
 - **`withWorkspaceFiles`** (`instance.ts` → `EdgeSessionStoreConfig`) runs one bounded Computer VFS read outside an agent turn, because completion happens before a turn exists and `EdgeFileSystem` has no bound VFS then. The directory picker (0.11.0) reuses the same accessor.
 - **`dsh-client-ui-reference`** left the exclusion list and joined the reviewed boot graph, so the composer's `@` picker is upstream UI.

### User-visible behavior

 - `@` in the composer lists workspace entries; typing `dir/` descends one level (one VFS call per keystroke, no recursive index).
 - `@` also lists other sessions, filterable by title; a mentioned session's snapshot is appended to the model request as untrusted context.
 - Paths outside the working directory (`@../`) produce no candidates.

### Notes
 - Agent-scoped Remotes (`fileReferences/list`, `sessionReferenceResolver/candidates`, like `commands/*` before them) resume a cold session through the upstream `SessionController` and keep it resident until Durable Object eviction; turns still open one agent per turn.
 - The Edge ranker cannot reuse upstream scoring: it is private to the `node:fs`-bound `WorkspaceFileSearch` in `dsh-file-reference-local`.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| `SessionReferenceResolver` | Reuse | One `ctx.plugin()` call + TYPERT registration |
| `FileReferenceService` seam | Reuse | — |
| `EdgeFileReferenceService` | Bridge | Computer VFS provider (`edge-file-reference.ts`) |
| `withWorkspaceFiles` accessor | Bridge | VFS access outside a turn |
| `dsh-client-ui-reference` | Reuse | Un-excluded in the Web assembly |

## History

Before 0.11.0 neither host package was installed; the "already mounted" client contribution was only the generated Remote client in `dsh-api-remotes`, while the composer UI was explicitly excluded from the assembly.
