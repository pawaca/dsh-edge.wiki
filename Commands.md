# Commands
Edge adaptation of the upstream slash command registry and execution system.

Upstream reference: [Commands](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/commands)

## What Upstream Provides

The commands subsystem (`dsh-commands`) enables direct execution of plugin-registered slash commands against a specific agent without creating model messages:

  - **CommandRegistry** — plugins register named commands with a handler, description, and optional input descriptor (hint text, image support). Commands can be global or agent-scoped.
  - **Execution flow** — `parseCommand()` resolves the slash prefix, the registry validates input and image admission, lifecycle events (`command/run`, `command/done`) bracket the handler invocation, and results render directly to UI without model involvement.
  - **Discovery** — adapters query the registry for `CommandDescriptor` objects (handlers excluded). `commands/change` events notify clients when commands are registered or unregistered.

## Current Edge Status: Implemented

Merged in [#122](https://github.com/pawaca/dsh-edge/pull/122). The upstream `CommandRuntime` (`dsh-commands`) is installed as a cordis plugin:

  - **CommandRuntime** (`ctx.commands`) — installed after `AgentRegistry` (provides the `agent` lookup). The `@Remote`-decorated `list()` and `execute()` methods are auto-routed by `TypertGatewayService`.
  - **TYPERT registered** — `commands/list` and `commands/execute` RPC endpoints are served by the Typert gateway, replacing the previous manual stub.
  - **`handleEdgeRemote` stub removed** — the entire `edge-remotes.ts` file was deleted. No manual RPC stubs remain in the codebase.
  - **Client UI** — `dsh-client-ui-commands` (in the Web client bundle) renders the `/` command menu in the composer and queries the live `CommandRuntime` catalog.

No Edge-owned commands are registered yet. Since 0.11.0 the upstream `dsh-plan-mode` plugin registers `/plan` (`/plan`, `/plan <message>`, `/plan off`) through `ctx.inject(['commands'])`; see [Plan Mode](Plan-Mode). Since 0.22.0 ([#279](https://github.com/pawaca/dsh-edge/pull/279)) upstream `dsh-command-compact` registers `/compact` (see [Compaction](Compaction)), so `commands/list` returns `compact` and `plan`. Upstream `/goal` (`dsh-command-goal`) is not mounted yet: its rounds must run inside Edge turns first (see [Goal](Goal), fix in review in [#280](https://github.com/pawaca/dsh-edge/pull/280)). Upstream `/feedback` (`dsh-command-feedback`) is not mounted: it stores an anonymous user id through `node:fs` under the Harness home, which Workers cannot persist. Any plugin calling `ctx.commands.register(...)` will have its commands appear in the client `/` menu and be executable.

## Relationship with Skills

Skill invocation via `/name` in the composer does **not** go through the command system in the current upstream version (0.1.1-rc.2). `ToolSkill` handles `/name` gestures via `agent/pre-step` hooks independently of `CommandRuntime`. No upstream package bridges skills → commands.

The client-side `/` menu shows both command candidates (from `ui-commands`, backed by `commands/list`) and skill candidates (from `ui-skill`, backed by `skills.list`). They coexist as separate input trigger sources with different priorities.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| CommandRuntime (server) | Reuse | ✅ Installed, TYPERT registered |
| Client UI (`ui-commands`) | Reuse | ✅ Renders commands menu |
| `commands/list` RPC | Typert gateway | ✅ Auto-routed (stub removed) |
| `commands/execute` RPC | Typert gateway | ✅ Auto-routed |

## TODO

> ([#123](https://github.com/pawaca/dsh-edge/issues/123)) **Register skill management slash commands.** Register `/skill-create`, `/skill-list`, `/skill-delete` as Edge-owned commands via `ctx.commands.register()`. The host command contract has no interactive input (`CommandInputDescriptor` is `{ hint, images? }`, results are `success | error`), so `/skill-create` takes its body from `rawInput`; a `/skill-delete` confirmation can ask through `ctx.userQuestions` (available since 0.11.0).
