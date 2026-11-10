# Right Sidebar

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

0.35.0 retains the [Trajectory](Trajectory) view with bounded live raw results and explicit unavailable states. [Copy as Markdown](Session-Export) has separate event, byte and concurrency limits; large histories use streaming log download.

The per-session docking surface beside the conversation, where workspace files, the directory tree, web pages, and subagent conversations open as tabs.

Upstream reference: [Right Sidebar documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/sidebar-right)

## What Upstream Provides

`@deepseek-ai/dsh-client-ui-sidebar-right` gives each session one column of panes and tabs. Content is addressed (see [Client Resources](Client-Resources)): a tab type registers which addresses it opens, and `ctx.sidebarRight` opens, splits, floats, and closes tabs. Shipped tab types:

  - **`guide`** — the product's own entry page.
  - **`text`** — Document Preview for a workspace file (`@deepseek-ai/dsh-client-ui-sidebar-documentpreview`).
  - **`files`** — the workspace directory tree, listed lazily and watched for changes (`@deepseek-ai/dsh-client-ui-sidebar-files`).
  - **`browser`** — an in-app browser tab (`@deepseek-ai/dsh-client-ui-sidebar-browser`).
  - **`subagentchat`** — a subagent's conversation, opened from its parent.

## Edge Status

✅ Direct reuse since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)): the sidebar and all five tab types are in the statically assembled Web client.

  - **Files and preview** read the workspace through the upstream `workspaceFiles` Remote, served by Edge over the Durable Object VFS (see [Workspace Files API](Workspace-Files-API)). Since 0.19.0 Edge implements `FileSystem.watch` over its own `fs/observed` writes, so an open tree or preview refreshes after the agent's file tools write.
  - **Browser tab**: Edge keeps chat links opening in a new browser tab by default; the in-app tab is one setting away (Settings → General → "Open chat links in"). Many sites refuse to render inside its frame.
  - **Not offered**: the terminal tab (`@deepseek-ai/dsh-client-ui-sidebar-terminal`) needs persistent PTY sessions, tracked in [#99](https://github.com/pawaca/dsh-edge/issues/99) (see [PTY Session](PTY-Session)).
