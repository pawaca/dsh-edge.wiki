# Deliverables
What a turn hands to the user: files the model declares with `present`, and the files the turn changed. Edge ships the Web panel and, since 0.22.0, the `present` tool; it does not track workspace changes.

Upstream reference: [Deliverables documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.2/docs/subsystems/deliverables.md)

## What Upstream Provides

The deliverables package group has two Host halves and one Web panel:

  - **`present` tool** (`@deepseek-ai/dsh-tool-present`) — the model declares finished files (`PresentedFile`: a path and an optional description). The declaration is recorded in a log-only session event; the files stay at their source paths.
  - **Workspace changes** (`@deepseek-ai/dsh-workspace-changes`, `ctx.workspaceChanges`) — after each turn, a summary of the files the turn changed (`WorkspaceChangesSummary`), and on request a unified diff per file (`WorkspaceFileDiff`). Upstream captures git working-tree snapshots and file-tool writes to build it.
  - **Deliverables panel** (`@deepseek-ai/dsh-client-ui-deliverables`) — renders both in the conversation: the presented files, and a per-turn changed-files card with diffs.

## Current Edge Status

⚠️ Partial.

| Part | Edge |
|---|---|
| Deliverables panel | Shipped in the Web client (0.19.0). Shows presented files since 0.22.0. Each card offers the sidebar preview. The Edge has no desktop, so it answers the cards' Host check (`GET /api/present.host`) with `available: false`. The cards then say files cannot open in external apps, and `POST /api/present.open` returns 409, as upstream does without a desktop. Upstream serves both routes from the package's own server half, which also needs workspace changes and native-command launching, so the Edge does not mount it. |
| `present` tool | Mounted as-is since 0.22.0 ([#282](https://github.com/pawaca/dsh-edge/pull/282)): it records a `deliverables/presented` event for files the session filesystem can stat. |
| Workspace changes | Not mounted — P2 gap. Upstream snapshots a git working tree on the host; Edge's workspace is the Durable Object VFS (see [Filesystem](Filesystem)), so it needs an Edge-owned change source. File-tool writes are already observed for the Files tab (`fs/observed`, see [Workspace Files API](Workspace-Files-API)). |
