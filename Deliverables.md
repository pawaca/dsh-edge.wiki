# Deliverables
What a turn hands to the user: files the model declares with `present`, and the files the turn changed. Edge ships the Web panel, the `present` tool (since 0.22.0), and, since 0.32.0, the changed-files card for file-tool edits.

Historical upstream reference (0.2.1-rc.4): [Deliverables documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/deliverables.md)

## What Upstream Provides

The deliverables package group has two Host halves and one Web panel:

  - **`present` tool** (`@deepseek-ai/dsh-tool-present`) — the model declares finished files (`PresentedFile`: a path and an optional description). The declaration is recorded in a log-only session event; the files stay at their source paths.
  - **Workspace changes** (`@deepseek-ai/dsh-workspace-changes`, `ctx.workspaceChanges`) — after each turn, a summary of the files the turn changed (`WorkspaceChangesSummary`), and on request a unified diff per file (`WorkspaceFileDiff`). Upstream captures git working-tree snapshots and file-tool writes to build it.
  - **Deliverables panel** (`@deepseek-ai/dsh-client-ui-deliverables`) — renders both in the conversation: the presented files, and a per-turn changed-files card with diffs.

## Current Edge Status

⚠️ Partial: file-tool edits only.

| Part | Edge |
|---|---|
| Deliverables panel | Shipped in the Web client (0.19.0). Shows presented files since 0.22.0, and changed files since 0.32.0. Each card offers the sidebar preview. Since 0.32.0 ([#391](https://github.com/pawaca/dsh-edge/pull/391)) the package's Host half is mounted as is, in the read-only `sandboxPolicy` scope the file-read controller uses. It serves `/api/present.*` and `/api/changes.*`, which replace the Edge's own present handlers. With no desktop it answers `GET /api/present.host` with `available: false` and refuses `POST /api/present.open` with 409 before reading the event, as before. It also adds upstream's `ui:deliverable-file-references` section to the system prompt: link every existing file to its path, show primary results inline, and use `present` when a card helps. |
| `present` tool | Mounted as-is since 0.22.0 ([#282](https://github.com/pawaca/dsh-edge/pull/282)): it records a `deliverables/presented` event for files the session filesystem can stat. |
| Workspace changes | **Replacement** since 0.32.0 ([#391](https://github.com/pawaca/dsh-edge/pull/391)): `EdgeWorkspaceChanges` (`edge-workspace-changes.ts`) serves `ctx.workspaceChanges` in upstream's documented no-git mode, since a Worker runs no git. Shell and Linux container edits are not listed (see below). |

### **Replacement** Changed files from file-tool edits (0.32.0)
The recorder hooks the same seams as upstream's: `tools/pre-execute` binds a tool call to its session's recorder, and `fs/write-intent` and `fs/edit-intent` capture a `write` or `edit` target before its first edit in the turn. Each captured path is captured again at `agent/turn-stopping` (or at `turn/end` when tool results settled later), compared, and announced with a `workspace/changes {turn}` event; `/api/changes.summary` and `/api/changes.diff` serve the summary and per-file comparisons.

What it records and how it compares:
- **Scope:** top-level sessions only; subagents are not recorded. File-tool calls inside `run_code` (PTC mode) are covered.
- **Comparison:** as upstream's, three context lines, and a comparison past 100 ms shown as whole-file replacement. A NUL byte in the first 8,000 bytes makes the file binary. A file over 2 MiB is oversized. An unchanged rewrite is not listed, and a difference only in the final newline compares as unchanged.
- **Line bound:** unlike upstream, a side over 20,000 lines is also oversized, because a comparison allocates per line: a million short lines peaked at 265 MiB of heap, past a Durable Object's 128 MiB.
- **Paths:** `path` is relative inside the working directory and absolute outside it, and `/tmp` outside it is excluded.

Copies and lifetime:
- **Where copies live:** in the VFS under `/.dsh/workspace-changes/<session>/<sha1>`, instead of the Host's temporary directory, so a turn holds at most two file contents in memory.
- **Reclaim:** the copies keep their blobs referenced, so the VFS content reclaim (see [Filesystem](Filesystem)) leaves them alone.
- **Cleanup:** a disposed session's copies are removed, and the previous activation's before the next capture.
- **Lifetime:** summaries live with the resident session, as upstream's live with their Session.
- **Cost:** a turn whose one `write` creates a file writes 31 more rows; turns without file-tool edits write the same rows as before.

Not yet covered: files changed only through `bash` or in the Linux container. That needs a turn-start view of the VFS, its `rev` counter plus each changed file's turn-start content, which hooks on file-tool intents cannot give.
