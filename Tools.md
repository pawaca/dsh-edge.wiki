# Tools

Current Edge contract: 0.35.0 / Harness 0.2.2-rc.1. See [Tool Executors](Tool-Executors) for the native/PTC split.

Upstream reference: [Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)

## Registry, policy and execution

Edge mounts the published `dsh-tools` registry and `dsh-tool-executor-native` globally. `ctx.tools.register(defineTool(...))` remains the public seam for typed parameters, output values and rendered content. The registry resolves the nearest scoped executor for descriptions and call batches; it no longer selects PTC with `presentAs()`.

The native and PTC executors reuse upstream's shared invocation pipeline: pre-execute policy, monotonic guards, execution wrappers, the tool body, post-execute policy, final content transformation and result notification. Cancellation is cooperative; an ordinary tool failure becomes a structured result. Neither cancellation nor retries undo external effects.

The `ptc` preset mounts `dsh-tool-executor-ptc` in the Agent scope with `maxParallelSubCalls: 4`. It exposes `run_code` and its generated SDK, with `workflow` and `ralph` denied. Only Worker Loader deployments offer this preset. Direct mode retains native tools and gains no unavailable runtime capability.

## Reused plugins and Edge adapters

- Published file, goal, web, skill, user-question, todo, working-directory, Session-query, subagent and schedule tools remain composed through public services. Optional tools and provider-gated tools retain their availability restrictions.
- `EdgeFileSystem` serves file operations over the workspace VFS. Read-before-write observation remains enabled; filesystem patch/delete/move provider methods exist, but the `apply_patch` tool is disabled.
- `edge-fs-search.ts` implements `glob`/`grep` over the VFS with upstream schemas and formatting, bounded traversal and RE2 matching. It does not start ripgrep in the Worker.
- `createEdgeBashTool()` registers the Edge bash adapter. Its runtime provider selects the lightweight shell or, where available, the Linux Container. See [Bash](Bash).
- The Edge MCP adapter registers Streamable HTTP tools through the same registry; stdio is unavailable. See [MCP Client](MCP-Client).
- Spill, timeout, approval and file-observation policies use their public extension points. A spill may perform VFS I/O; no constant-time/no-I/O performance guarantee is implied.
- Session query tools are opt-in under Settings → DSH Edge → Optional tools. MCP resource tools appear only when a configured server declares resources. Workflow/ralph require the Worker Loader and are denied in the PTC preset.

## Presentation and storage boundaries

Web tool cards derive their presentation from call arguments, rendered content and persisted metadata. Live canonical values are distinct from their durable rendered projection. [Trajectory](Trajectory) offers byte-bounded live raw results and explicit unavailable responses; it does not reconstruct unbounded old values from history.

The registry, executors and Agent loop are upstream-owned. Edge owns runtime providers, storage, resource limits and platform-specific adapters, rather than a copied tool engine.

Sources: [composition](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/session-store.ts), [preset-scoped executor](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/agent-presets.ts), [baseline adaptation](Harness-0.2.2-Upgrade).
