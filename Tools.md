# Tools

> **0.35 alpha:** Earlier details on this page describe the 0.34 or older baseline. See [the Harness 0.2.2 upgrade](Harness-0.2.2-Upgrade) for new contracts, capability limits and acceptance status.
Edge adaptation of the upstream tool registration, schema, and execution pipeline.

Upstream reference: [Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)

## What Upstream Provides

`ToolRuntime` (`ctx.tools`) is the central tool registry and execution engine. It owns:

  - **Registration** — `register()` accepts a `ToolDefinition` built via `defineTool()`, with typed parameters, mandatory output schema (`ToolOutputDefinition` with `schema` + `render`), execution function, and UI presentation callbacks.
  - **Schema generation** — `schemas()` projects model-facing tool definitions through allowlists and restrictions.
  - **Execution pipeline** — a 7-stage waterfall: pre-execute (approval) → monotonic guard → around-dispatch → tool body → post-execute → finalizeContent → result emit. Each stage can allow, deny, replace, or observe. Composite tools use `deferContext()` / `concludeTurn()` on `ToolRunContext` for nested dispatch; `executionMode()` on the registry selects the active scheduling strategy.
  - **Concurrency** — tools optionally declare `isConcurrencySafe` to opt into parallel execution; the agent loop forms barriers and rolling pools accordingly. PTC (programmatic tool calling) mode adds a `run_code` tool whose TypeScript program calls the other tools; it needs a `ctx.ptcRuntime` (`ctx.codeRuntime` before upstream 0.2.0).

Individual tools are separate plugins (`ToolFs`, `ToolGoal`, `ToolWeb`) that call `ctx.tools.register()` during their `apply()`. The runtime doesn't know which tools exist — it only provides the registry and pipeline.

## What Edge Changed

### Direct Reuse ToolRuntime

`ToolRuntime` is installed as-is. The full execution pipeline — pre-execute waterfalls, guards, post-execute hooks, content finalization, schema projection — runs upstream code unmodified.

### Direct Reuse Upstream tool plugins

Eight upstream tool plugins are installed directly:

  - `ToolFs` — file read/write/edit/read_image (backed by `EdgeFileSystem`)
  - `ToolGoal` — create_goal/get_goal/update_goal
  - `ToolWeb` — web_search and web_fetch (fetch over the Workers global fetch since 0.10.0)
  - `ToolSkill` — `skill` (0.9.0)
  - `ToolAskUser` — `ask_user_question` over `ctx.userQuestions` (0.11.0, see [User Interaction](User-Interaction))
  - `dsh-plan-mode` — `exit_plan_mode` (0.11.0, see [Plan Mode](Plan-Mode))
  - `ToolTodo` — `todo_write` (0.21.0, see [Todo](Todo))
  - `ToolWorkingDirectory` — `working_directory` (0.27.0, see [Working Directory](Working-Directory))

Since 0.29.0 three more are mounted when they apply:

  - `dsh-tool-session-query` — `session_search`, `session_event_search`, `session_trace`, `session_event_trace`, `session_event_read`, off by default behind Settings → DSH Edge → Optional tools ([#367](https://github.com/pawaca/dsh-edge/pull/367), see [Session Query](Session-Query))
  - `dsh-mcp-resources` — `list_mcp_resources`, `list_mcp_resource_templates`, `read_mcp_resource`, while a configured MCP server declares resources ([#368](https://github.com/pawaca/dsh-edge/pull/368), see [MCP Client](MCP-Client))
  - `dsh-tool-ralph` — `ralph`, Isolated only, on the workflow engine with at most 100 rounds ([#365](https://github.com/pawaca/dsh-edge/pull/365), see [Workflow](Workflow))

### Replacement Edge glob and grep

`dsh-tool-fs-search` runs the packaged ripgrep binary through `ctx.subprocess`, which Workers cannot provide. Since 0.21.0 ([#270](https://github.com/pawaca/dsh-edge/pull/270)) `src/edge-fs-search.ts` registers upstream's `glob` and `grep` with the same names, parameter and output schemas, result text, search cards, and formatted-result spill, importing upstream's exported helpers, and runs the search over the workspace VFS. Since 0.29.0 ([#366](https://github.com/pawaca/dsh-edge/pull/366)) `grep` skips what `.rgignore`, `.ignore`, and (inside a git repository) `.gitignore` files exclude, as ripgrep's defaults do, while `glob` keeps upstream's `--no-ignore` and lists ignored files. See [Filesystem](Filesystem) for how it differs from ripgrep.

### Replacement Edge bash tool

`createEdgeBashTool()` registers a custom `bash` tool via the standard `ctx.tools.register()` API. It uses `defineTool()` with the same schema vocabulary as upstream tools, including the mandatory `output` field with typed `schema` (executionId, status, timedOut, exitCode, stdout, stderr, outputTruncated) and `render()` callback. The tool executes commands through `just-bash` (a pure-JS shell) against the Computer VFS, instead of upstream's `node:child_process`. It does not declare `isConcurrencySafe` — defaulting to exclusive scheduling, which is correct for shell commands against a shared filesystem.

The registration goes through `ctx.effect()` so the tool is tied to the cordis lifecycle and properly cleaned up on disposal.

### Direct Reuse Pipeline extensions

`SpillPolicy` (post-execute output truncation) and `TimeoutPolicy` (tool call timeout) are installed as-is and participate in the upstream pipeline without Edge-specific code.

## What Edge Did NOT Change

  - Tool registration API, schema DSL, and validation
  - 7-stage execution pipeline and waterfall semantics
  - Concurrency scheduling and barrier logic
  - `deferContext()` / `concludeTurn()` — used by composite upstream tools (e.g., ToolGoal); Edge's bash tool is a leaf tool
  - `executionMode()` — owned by the upstream `ToolRuntime` service
  - PTC mode transport — Edge only supplies the `ctx.ptcRuntime` it needs (`ctx.codeRuntime` before 0.19.0). Since 0.18.0 ([#235](https://github.com/pawaca/dsh-edge/pull/235)) every deployment presents tools natively; the session's preset decides the presentation, and only the PTC mode preset (`ptc`, Worker Loader deployments) switches a session to `run_code` through `presentAs('ptc')` (see [PTC Runtime](PTC-Runtime))
  - UI presentation vocabulary (card types, diff views, terminal views)
  - Error handling (ToolArgsError, ToolOutputError, ToolNotFoundError)
  - Scoped registration and restriction filtering

## Performance Characteristics

### Tool registration

All tools register during `EdgeSessionStore.initialize()`. Registration is synchronous schema compilation — no I/O. The bash tool registers via `ctx.effect()` which adds one cordis lifecycle entry. Total registration cost: negligible (sub-millisecond for all tools combined).

### Execution pipeline overhead

Each tool call traverses the 7-stage pipeline. Edge adds no custom stages — only upstream's `SpillPolicy` (checks output byte length, conditionally spills to VFS) and `TimeoutPolicy` (wraps execution in `AbortSignal.timeout()`). Both are O(1) per call. The pipeline itself is synchronous waterfall dispatch with no I/O between stages.

### Bash tool execution

The bash tool's performance is dominated by `just-bash` command parsing and VFS I/O, not the tool pipeline. See the [Bash](Bash) wiki for detailed bash performance analysis.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| ToolRuntime | Reuse | One `ctx.plugin()` call |
| ToolFs, ToolGoal, ToolWeb, ToolSkill, ToolAskUser, PlanModeController, ToolTodo, ToolWorkingDirectory | Reuse | Eight `ctx.plugin()` calls |
| glob, grep | Replace | `edge-fs-search.ts` over the workspace VFS, upstream schemas and rendering |
| SpillPolicy, TimeoutPolicy | Reuse | Two `ctx.plugin()` calls |
| Edge bash tool | Replace | `createEdgeBashTool()` via `defineTool()` |

> **Key observation**: The tool subsystem is a textbook example of the architecture charter's "maximize upstream leverage" principle. Edge uses the standard `defineTool()` + `ctx.tools.register()` API to plug in its custom bash implementation — the same API any upstream tool plugin uses. The runtime, pipeline, schema system, and UI vocabulary are entirely upstream. Edge owns exactly one tool definition.
