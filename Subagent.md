# Subagent

Implemented in 0.13.0 (one-shot delegation) and 0.14.0 (background mode, resident lifecycle). The upstream `SubagentRuntime` with the in-process spawn provider runs inside the same Durable Object as the parent agent.

Upstream reference: [Subagent](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subagent)

## What Upstream Provides

`SubagentRuntime` (`ctx.subagents`) enables agents to delegate work to child agents. It supports two delegation patterns:

  - **One-shot runs** — a parent spawns a child that executes once and returns structured output. Provider-based: multiple backends (spawn, fork, ACP) coexist.
  - **Continuable children** — persistent child sessions with FIFO inbox, cold recovery, and lifecycle management. The parent can follow up, interrupt, or receive reports from the child.

Key capabilities: depth-limited delegation, tool filtering per child, per-child persona, structured output schema, tree-scoped cancellation, and three-tier child enumeration (live → cache → persistence).

## Edge Implementation

### One-Shot Delegation (0.13.0, #156)

The upstream `SubagentRuntime`, `spawn-in-process` provider, and `dsh-tool-subagent` are mounted as-is inside the owner Durable Object. The child agent runs inside the same cordis Context and shares the parent's workspace VFS, shell backend, and LLM adapter. Delegation depth is capped at one level (`maxDepth: 1`).

  - Child session events broadcast through the existing mux WebSocket downlink. The upstream `dsh-client-ui-subagent` lineage switcher renders in the browser banner.
  - `EdgeAgentPresets` implements `composedPreset()` and `composeFrom()` so the child session header records the correct preset and the child's scope chain inherits the global composition.
  - The subagent typert is registered, enabling the browser's `subagents/list` RPC.
  - The `subagent` tool is exempt from the short-tool pool's 60-second execution deadline (#160). Child tools dispatched by the child agent still go through the pool normally.
  - User cancellation cascades to the child. The cancel cause carries a readable message (#160).
  - Child agents inherit the parent's Computer shell binding through an `agent/created` listener. Disposal releases the child binding automatically.

### Background Mode (0.14.0, #163)

`enableRunInBackground` is enabled on the subagent tool. The model can dispatch a subagent with `run_in_background: true` to get a job id immediately and continue working. When the child finishes, the parent receives a completion notice. Results are collected with `job_output`; running children are cancelled with `job_kill`. See [Background Jobs](Background-Jobs) for the registry details.

### Resident Agent Lifecycle (0.14.0, #165)

The resident agent lifecycle ensures that background subagents survive across turns:

  - The workspace handle opens once on first turn and persists alongside the agent, so background subagents no longer hit a closed handle.
  - The spill store filesystem binding persists alongside the workspace, so large tool results from background subagents no longer fail with "no workspace filesystem bound".
  - The `LocalJobRegistry` scope stays alive between turns, so jobs are not deleted at turn end.

## Limitations

  - **Depth cap** — delegation depth is limited to one level (`maxDepth: 1`). No nested subagents.
  - **Continuable mode not enabled** — only one-shot delegation is supported. No persistent child sessions, FIFO inbox, or cold recovery.
  - **DO-internal only** — child agents run inside the same Durable Object as the parent. No cross-DO or Container-isolated delegation.
  - **Concurrency cap** — background subagents share the 3-job concurrency limit from the `LocalJobRegistry`.
  - **Per-child model selection** — not enabled. Children inherit the parent's provider and model.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| SubagentRuntime | Installed | `dsh-subagent` + `spawn-in-process` provider, typert registered |
| Subagent tool | Installed | `dsh-tool-subagent`, `maxDepth: 1`, short-tool exempt |
| EdgeAgentPresets | Complete | `resolve`, `mount`, `composedPreset`, `composeFrom` |
| Background mode | Enabled | `enableRunInBackground`, via `LocalJobRegistry` |
| Child shell binding | Automatic | `agent/created` listener, auto-disposed |
| Session events | Broadcast | Child events via mux WebSocket downlink |
| Lineage switcher | Connected | Browser banner shows child sessions |
| Resident lifecycle | Implemented | Workspace, spill, jobs persist across turns |
| Session fork | Reuse | `forkSession()` — conversation branching, independent from delegation |
| Continuable mode | Not enabled | One-shot only |
| Cross-DO delegation | Not implemented | DO-internal only |
