# Todo
Upstream's model-maintained task list, mounted on Edge as-is since 0.21.0.

Historical upstream reference (0.2.1-rc.4): [Todo documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/todo.md)

## What Upstream Provides

`@deepseek-ai/dsh-tool-todo` owns a small durable vocabulary for one agent session's task list:

  - **`todo_write`** — a model-facing tool that replaces the whole list on every call (last write wins). Each `TodoItem` has a human-readable `content` line and one of three statuses: `pending`, `in_progress`, `completed`. Items have no id or priority.
  - **`todo/write` event** — each call is recorded as one whole-list snapshot in the session log; a replay projection folds the latest snapshot into the current list.
  - **Invariant companion** — checks the list shape whenever the event is written or replayed.

## Current Edge Status

✅ Mounted since 0.21.0 ([#268](https://github.com/pawaca/dsh-edge/pull/268)), unmodified.

  - **Configuration.** `allowParallelInProgress: true`, as in upstream's own composition, because Edge runs work in parallel through subagents, background commands, and workflows. The model-facing description follows that choice.
  - **Storage.** The list lives entirely in session events (`todo/write`), which Edge persists in Durable Object SQLite like any other event (see [Session Persistence](Session-Persistence)). The V4 session format already knows the event, so nothing migrates.
  - **Web client.** The `todos` projection reaches the browser the way every projection does, and `dsh-client-ui-conversation`'s todo dock renders it. The package's `./client` export is types only, so the client bundle is unchanged.

Nothing in the tool needs the host OS, so no Edge code is involved beyond the one `ctx.plugin()` call. Integration checks a `todo_write` call, its `todo/write` event, and the `todos` value in `session.list`.
