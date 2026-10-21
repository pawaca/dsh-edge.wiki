# Subagent

Implemented in 0.13.0 (one-shot delegation), 0.14.0 (background mode, resident lifecycle), and 0.24.0 (continuable subagents, control tools, fork). The upstream `SubagentRuntime` with the in-process spawn and fork providers runs inside the same Durable Object as the parent agent.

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

The upstream `SubagentRuntime`, `spawn-in-process` provider, and `dsh-tool-subagent` are mounted as-is inside the owner Durable Object. The child agent runs inside the same cordis Context and shares the parent's workspace VFS, shell backend, and LLM adapter. Delegation depth defaults to one level. Since 0.23.0 ([#288](https://github.com/pawaca/dsh-edge/pull/288)) the runtime mounts on its upstream `subagent` namespace, so upstream's Subagent card in Built-in plugins → Settings edits `maxDepth` (default 1) and `maxActiveSubagents` (default 8) live; the tool no longer fixes its own depth. Since 0.24.0 ([#296](https://github.com/pawaca/dsh-edge/pull/296)) the card's Model selection section edits `subagent-model-selection-settings`; see below.

  - Child session events broadcast through the existing mux WebSocket downlink. The upstream `dsh-client-ui-subagent` lineage switcher renders in the browser banner.
  - `EdgeAgentPresets` implements `composedPreset()` and `composeFrom()` so the child session header records the correct preset and the child's scope chain inherits the global composition.
  - The subagent typert is registered, enabling the browser's `subagents/list` RPC.
  - The `subagent` tool is exempt from the short-tool pool's 60-second execution deadline (#160). Child tools dispatched by the child agent still go through the pool normally.
  - User cancellation cascades to the child. The cancel cause carries a readable message (#160).
  - Child agents inherit the parent's Computer shell binding through an `agent/created` listener. Disposal releases the child binding automatically.

### Background Mode (0.14.0, #163)

From 0.14.0 to 0.23.x the subagent tool ran background children as one-shot jobs: `run_in_background: true` returned a job id, collected with `job_output` and cancelled with `job_kill` (see [Background Jobs](Background-Jobs)). 0.24.0 replaces this with continuable subagents.

### Continuable Subagents, Control Tools, and Fork (0.24.0, [#295](https://github.com/pawaca/dsh-edge/pull/295))

As in upstream's standard composition, `dsh-tool-subagent` runs with `backgroundMode: 'continuable'`, and two instances are mounted: `subagent` over the spawn provider (a fresh child) and `subagent_fork` over `dsh-subagent-fork-in-process` (a child seeded with the parent's completed turns, read from the durable log, so a fork from a cold-resumed parent sees its whole history). `run_in_background` defaults to true and returns a subagent id; the child's closing message wakes the parent for another turn.

Since 0.27.0 (upstream 0.2.1, [#324](https://github.com/pawaca/dsh-edge/pull/324)) every subagent is continuable: `run_in_background` and the `backgroundMode` option are gone, and `subagent` takes an optional `cwd` for the child's starting directory (see [Working Directory](Working-Directory)). Workflow children start through `startActivation` with `delivery: 'caller'`, so their result returns to the workflow run rather than waking the parent.

  - `dsh-tool-subagent-control` adds `send_message` (parent↔direct child; an idle or cold child resumes from storage, also after a restart) and `interrupt_agent` (stops the child's current turn, keeps the child and its queue); its `/list-agents` plugin adds `list_agents`.
  - Model-authored messages run inside the parent's tool call, so the child inherits the turn's workspace scope; with the resident workspace (below) a child keeps working after the parent's turn ends, as do the parent's wake-up turns.
  - The Web client's subagent panel (`subagents/prompt`) arrives outside any turn. The Edge resumes a cold parent first (upstream delivers only under a live parent), binds the parent's shell when it has none so a resumed child's `bash` works, and runs the call in the resident workspace's scope with the child's working directory.
  - As upstream, Stop on the parent does not stop running continuable children; `interrupt_agent` or the panel does.

### Model Selection (0.24.0, [#296](https://github.com/pawaca/dsh-edge/pull/296))

Upstream's `SubagentModelSelectionConfig` is served on `subagent-model-selection-settings`, which the Subagent card's Model selection section edits (off by default; turning it on with no model is refused on save). `modelSelectionSettings: true` requires a scoped preset Context, so `EdgeAgentPresets` mints a composition scope (`dsh-scope`) and `join` binds every agent's scope under it; both delegation tools mount there. Only `subagent` selects: each selecting instance registers its own `list_subagent_models` on the agent. `subagent_fork` children keep the parent's model.

Upstream records the allowed routes (`subagent/model-selection-policy`) only on a session that was never seeded. Edge sessions start blank and are resumed on first use, which seeds them, so `composeAgent` records the setting on a root session that has not run a turn yet. Children inherit the parent's policy.

### Resident Agent Lifecycle (0.14.0, #165)

The resident agent lifecycle ensures that background subagents survive across turns:

  - The workspace handle opens once on first turn and persists alongside the agent, so background subagents no longer hit a closed handle.
  - The spill store filesystem binding persists alongside the workspace, so large tool results from background subagents no longer fail with "no workspace filesystem bound".
  - The `LocalJobRegistry` scope stays alive between turns, so jobs are not deleted at turn end.
  - **Delegation context** (0.26.1, [#307](https://github.com/pawaca/dsh-edge/pull/307)) — children receive upstream's `subagent:delegation` runtime context (approval-requiring operations are rejected automatically; report the limitation instead of retrying), the `never` approval-policy statement, and the current date. Earlier releases filtered these out. See [System Prompt](System-Prompt).

## Limitations

  - **Depth cap** — delegation depth defaults to one level; the Subagent settings card changes it.
  - **DO-internal only** — child agents run inside the same Durable Object as the parent. No cross-DO or Container-isolated delegation.
  - **Concurrency** — continuable children are not jobs: `maxActiveSubagents` (default 8, Subagent settings card) bounds resident children, and model requests above the Workers six-connection limit queue.
  - **Fork model** — `subagent_fork` does not select a model; its children run on the parent's.
  - **`subagentCatalog` projection** — upstream now records child creation as session events; Edge does not yet expose this projection via the API.
  - **Browser image delivery** — upstream admits image parts in panel prompts to continuable children; the Edge path is not verified.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| SubagentRuntime | Installed | `dsh-subagent` + `spawn-in-process` and `fork-in-process` providers, typert registered |
| Subagent tools | Installed | `subagent` and `subagent_fork` (`dsh-tool-subagent`, continuable), depth from the `subagent` namespace, short-tool exempt |
| Control tools | Installed | `send_message`, `interrupt_agent`, `list_agents` (`dsh-tool-subagent-control`) |
| EdgeAgentPresets | Complete | `resolve`, `mount`, `composedPreset`, `composeFrom` |
| Background mode | Continuable | Default on; children resume from storage |
| Child shell binding | Automatic | `agent/created` listener, auto-disposed |
| Session events | Broadcast | Child events via mux WebSocket downlink |
| Lineage switcher | Connected | Browser banner shows child sessions |
| Resident lifecycle | Implemented | Workspace, spill, jobs persist across turns |
| Session fork | Reuse | `forkSession()` — conversation branching, independent from delegation |
| Cross-DO delegation | Not implemented | DO-internal only |
