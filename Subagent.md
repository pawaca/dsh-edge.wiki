# Subagent

Implemented in 0.13.0 (one-shot delegation) and 0.14.0 (background mode, resident lifecycle). The upstream `SubagentRuntime` with the in-process spawn provider runs inside the same Durable Object as the parent agent.

Upstream reference: [Subagent](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subagent)

## What Upstream Provides

`SubagentRuntime` (`ctx.subagents`) enables agents to delegate work to child agents. It supports two delegation patterns:

  - **One-shot runs** — a parent spawns a child that executes once and returns structured output. Provider-based: multiple backends (spawn, fork, ACP) coexist.
  - **Continuable children** — persistent child sessions with FIFO inbox, cold recovery, and lifecycle management. The parent can follow up, interrupt, or receive reports from the child.

Key capabilities: depth-limited delegation, tool filtering per child, per-child persona, structured output schema, tree-scoped cancellation, three-tier child enumeration (live → cache → persistence), inter-agent messaging (`sendMessage()`), and parent-owned `subagentCatalog` projection for direct-child discovery.

### New in upstream 0.1.5

  - **`subagentCatalog` projection** — each local child creation appends a `subagent/catalog` fact to the parent Session. The `subagentCatalog` projection exposes a direct-child list in Session observations and client snapshots, backed by `dsh-chunked-list` for immutable storage and O(D) view construction. Fork-inherited facts are excluded.
  - **`sendMessage()` API** — exact live Agent can message a direct continuable child; a resident continuable child can also message its direct parent. Browser continuation prompts independently select Queue or Steer and may carry image parts, with attachment admission enforced before inbox acceptance.
  - **Agent route defaults** — DSH SDK provider publishes immutable `agentRouteDefaults` for instance provider/model defaults before exact-route preflight; `start()` retains ownership of direct callers and the output cap.
  - **Controller attachment** — `attachController(name)` must be present before `start()` can accept work for that owner; `dsh-tool-jobs` attaches one automatically.

## Edge Implementation

### One-Shot Delegation (0.13.0, #156)

The upstream `SubagentRuntime`, `spawn-in-process` provider, and `dsh-tool-subagent` are mounted as-is inside the owner Durable Object. The child agent runs inside the same cordis Context and shares the parent's workspace VFS, shell backend, and LLM adapter. Delegation depth defaults to one level. Since 0.23.0 ([#288](https://github.com/pawaca/dsh-edge/pull/288)) the runtime mounts on its upstream `subagent` namespace, so upstream's Subagent card in Built-in plugins → Settings edits `maxDepth` (default 1) and `maxActiveSubagents` (default 8) live; the tool no longer fixes its own depth. The card's model-selection section is not served yet (planned for 0.24).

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

  - **Depth cap** — delegation depth defaults to one level; the Subagent settings card changes it.
  - **Continuable mode not enabled** — only one-shot delegation is supported. No persistent child sessions, FIFO inbox, or cold recovery.
  - **DO-internal only** — child agents run inside the same Durable Object as the parent. No cross-DO or Container-isolated delegation.
  - **Concurrency cap** — background subagents share the 3-job concurrency limit from the `LocalJobRegistry`.
  - **Per-child model selection** — not enabled. Children inherit the parent's provider and model.
  - **`subagentCatalog` projection** — upstream now records child creation as session events; Edge does not yet expose this projection via the API.
  - **Inter-agent messaging** — upstream `sendMessage()` allows model-authored parent↔child messages; Edge does not enable this (one-shot children have no inbox after settlement).
  - **Browser image delivery** — upstream admits image parts in browser continuation prompts to continuable children; Edge does not support this path.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| SubagentRuntime | Installed | `dsh-subagent` + `spawn-in-process` provider, typert registered |
| Subagent tool | Installed | `dsh-tool-subagent`, depth from the `subagent` namespace, short-tool exempt |
| EdgeAgentPresets | Complete | `resolve`, `mount`, `composedPreset`, `composeFrom` |
| Background mode | Enabled | `enableRunInBackground`, via `LocalJobRegistry` |
| Child shell binding | Automatic | `agent/created` listener, auto-disposed |
| Session events | Broadcast | Child events via mux WebSocket downlink |
| Lineage switcher | Connected | Browser banner shows child sessions |
| Resident lifecycle | Implemented | Workspace, spill, jobs persist across turns |
| Session fork | Reuse | `forkSession()` — conversation branching, independent from delegation |
| Continuable mode | Not enabled | One-shot only |
| Cross-DO delegation | Not implemented | DO-internal only |
