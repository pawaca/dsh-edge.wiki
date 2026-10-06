# Client Resources
The Web client's model for turning an address into live data — what lets a sidebar tab, a preview, or a reference chip show a file or a subagent conversation.

Upstream reference: [Client Resources documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/client-resources)

## What Upstream Provides

`@deepseek-ai/dsh-client-resources` provides the `ctx.resources` service and the `useResource` hook:

  - **Addresses** — `dsh-resource://<type>/…` URLs. `file` addresses a workspace file under a session (`dsh-resource://file/session/<id>/<path>`); `subagentchat` addresses a child conversation.
  - **Providers** — a package that owns a protocol registers a provider; readers get a value with loading, ready, and failure states.
  - **Holding and releasing** — a reader holds a resource while it is shown and releases it when closed, so providers can stop watching.

## Edge Status

✅ Direct reuse since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)). The service runs entirely in the browser.

  - The `file` provider's value is file metadata: a first `stat`, then a new version whenever the file changes. Content is loaded separately through Remote calls. Both go through the upstream `workspaceFiles` Remote, which Edge serves from the Durable Object VFS (see [Workspace Files API](Workspace-Files-API)); the change stream follows Edge's `fs/observed` writes.
  - The `subagentchat` provider's value holds a `SessionReference` to the child conversation until the resource closes (see [Session Reference](Session-Reference) and [Subagent](Subagent)).
  - Consumers: [Right Sidebar](Right-Sidebar) tabs, Document Preview, and session references in the conversation (see [Session Reference](Session-Reference)).
