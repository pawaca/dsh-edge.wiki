# Deliverables
What a turn hands to the user: files the model declares with `present`, and the files the turn changed. Edge ships the Web panel but not the two Host services that feed it.

Upstream reference: [Deliverables documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/subsystems/deliverables.md)

## What Upstream Provides

The deliverables package group has two Host halves and one Web panel:

  - **`present` tool** (`@deepseek-ai/dsh-tool-present`) — the model declares finished files (`PresentedFile`: a path and an optional description). The declaration is recorded in a log-only session event; the files stay at their source paths.
  - **Workspace changes** (`@deepseek-ai/dsh-workspace-changes`, `ctx.workspaceChanges`) — after each turn, a summary of the files the turn changed (`WorkspaceChangesSummary`), and on request a unified diff per file (`WorkspaceFileDiff`). Upstream captures git working-tree snapshots and file-tool writes to build it.
  - **Deliverables panel** (`@deepseek-ai/dsh-client-ui-deliverables`) — renders both in the conversation: the presented files, and a per-turn changed-files card with diffs.

## Current Edge Status

⚠️ Partial.

| Part | Edge |
|---|---|
| Deliverables panel | Shipped in the Web client (0.19.0). With neither Host half mounted it has nothing to show. |
| `present` tool | Not mounted — P2 gap. |
| Workspace changes | Not mounted — P2 gap. Upstream snapshots a git working tree on the host; Edge's workspace is the Durable Object VFS (see [Filesystem](Filesystem)), so it needs an Edge-owned change source. File-tool writes are already observed for the Files tab (`fs/observed`, see [Workspace Files API](Workspace-Files-API)). |
