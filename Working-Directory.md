# Working Directory
Upstream's per-session active directory and its `working_directory` tool, mounted on Edge since 0.27.0.

Historical upstream reference (0.2.1-rc.4): [Working Directory documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/working-directory.md)

## What Upstream Provides

Upstream 0.2.1 separates the directory a session started in from the directory it works in now:

  - **`ctx.workingDirectory`** (`@deepseek-ai/dsh-working-directory`) — `get(session)` reads the committed directory, `ensure(agent)` checks it still exists and falls back to the original project if it disappeared, and `set(agent, path)` validates and records a change. The session header keeps the original project; each change is a durable `working-directory/change` event.
  - **Model context** — the current directory reaches the model as a required user-context snapshot on the first request and after each change, even when optional runtime context is off. It never enters the system prompt.
  - **`working_directory` tool** (`@deepseek-ai/dsh-tool-working-directory`) — reports the current directory, or changes it with one optional `cd` argument.
  - **Scope** — a change applies to one session. Relative file operations, newly started commands, instruction discovery, skills, and file completion follow it; sandbox roots and project membership stay with the original project.

## Current Edge Status

✅ Mounted since 0.27.0 ([#324](https://github.com/pawaca/dsh-edge/pull/324)), with the upstream baseline 0.2.1-rc.2. Both packages run unmodified; Edge supplies the filesystem and the callers.

  - **Fallback.** `defaultDirectory: '/workspace'`, the Edge workspace root, because a Worker has no process directory.
  - **A directory nothing has used yet.** The service checks the directory on every prompt, and a fresh deployment's `/workspace` exists only once a command or write creates it in the VFS. The Edge filesystem therefore reports a session's starting directory as an existing, empty directory until then; without this the first message on a new deployment failed.
  - **Callers that follow it.** The Edge's own tools resolve against the current directory rather than the header: `bash` (every route, through `ensure`), `glob` and `grep` (`edge-fs-search.ts`), `@` file completion (`edge-file-reference.ts`), workspace skills (`edge-workspace-skills.ts`), and the `/` skill list in the Web composer, which reads a cold session's `workingDirectory` projection.
  - **System prompt.** The Edge persona no longer states a directory, so it cannot contradict the session after `working_directory` moves it; it says only that files under `/workspace` persist across sessions (see [System Prompt](System-Prompt)).
  - **Storage.** `working-directory/change` is a V4 event persisted like any other (see [Session Persistence](Session-Persistence)). Release 0.26 cannot read it, so a session that recorded a change cannot be rolled back to 0.26.

| Component | Status | Notes |
|---|---|---|
| `dsh-working-directory` | ✅ Reused unmodified | `defaultDirectory: '/workspace'` |
| `dsh-tool-working-directory` | ✅ Reused unmodified | `working_directory` tool |
| Starting directory before first use | ✅ Edge-owned | Reported as an empty directory by the Edge filesystem |
| Edge tools following the directory | ✅ Edge-owned | bash, glob, grep, file completion, workspace skills |
