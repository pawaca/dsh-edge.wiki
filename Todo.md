# Todo
Upstream's model-maintained task list. Not yet offered on Edge.

Upstream reference: [Todo documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/subsystems/todo.md)

## What Upstream Provides

`@deepseek-ai/dsh-tool-todo` owns a small durable vocabulary for one agent session's task list:

  - **`todo_write`** — a model-facing tool that replaces the whole list on every call (last write wins). Each `TodoItem` has a human-readable `content` line and one of three statuses: `pending`, `in_progress`, `completed`. Items have no id or priority.
  - **`todo/write` event** — each call is recorded as one whole-list snapshot in the session log; a replay projection folds the latest snapshot into the current list.
  - **Invariant companion** — checks the list shape whenever the event is written or replayed.

## Current Edge Status

⚠️ Not mounted. The tool, its event, and its projection are absent, so the agent keeps no todo list. This is a P2 gap in the upstream parity manifest, tracked with `grep`/`glob` and `AGENTS.md` instruction loading in [#234](https://github.com/pawaca/dsh-edge/issues/234).

Nothing in the tool needs the host OS: the list lives entirely in session events, which Edge already persists in Durable Object SQLite (see [Session Persistence](Session-Persistence)). Porting it is mostly mounting the package and its client rendering, then checking the session-format and replay paths.
