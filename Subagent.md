# Subagent
One-shot foreground delegation. Shipped in 0.13.0.

Upstream reference: [Subagent](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subagent)

## What Upstream Provides

`SubagentRuntime` (`ctx.subagents`) enables agents to delegate work to child agents. It supports two delegation patterns:

  - **One-shot runs** — a parent spawns a child that executes once and returns structured output. Provider-based: multiple backends (spawn, fork, ACP) coexist.
  - **Continuable children** — persistent child sessions with FIFO inbox, cold recovery, and lifecycle management. The parent can follow up, interrupt, or receive reports from the child.

Key capabilities: depth-limited delegation, tool filtering per child, per-child persona, structured output schema, tree-scoped cancellation, and three-tier child enumeration (live → cache → persistence).

## Current Edge State

**One-shot delegation is implemented** (0.13.0). The upstream `SubagentRuntime`, `spawn-in-process` provider, and `dsh-tool-subagent` are mounted as-is inside the owner Durable Object.

### What works

- The LLM can delegate focused subtasks via the `subagent` tool. The child agent runs inside the same cordis Context and shares the parent's workspace VFS, shell backend, and LLM adapter.
- Delegation depth is capped at one level (`maxDepth: 1`).
- Child session events broadcast through the existing mux WebSocket downlink. The upstream `dsh-client-ui-subagent` lineage switcher renders in the browser banner.
- `EdgeAgentPresets` implements `composedPreset()` and `composeFrom()` so the child session header records the correct preset and the child's scope chain inherits the global composition.
- The subagent typert is registered, enabling the browser's `subagents/list` RPC.
- The `subagent` tool is exempt from the short-tool pool's 60-second execution deadline. Child tools dispatched by the child agent still go through the pool normally.
- User cancellation cascades to the child. The cancel cause carries a readable message.

### What is not yet implemented

- **Continuable children** — requires `ctx.jobs` (Background Jobs #100). One-shot only.
- **Background mode** — `enableRunInBackground: false`. The model waits for the child to finish.
- **Multi-level nesting** — `maxDepth: 1`. A child cannot delegate further.
- **Per-child model selection** — not enabled. Children inherit the parent's provider and model.

## Architecture Summary

| Component | Status | Edge Code |
|---|---|---|
| SubagentRuntime | ✅ Installed | `session-store.ts` — upstream plugin, typert registered |
| Spawn-in-process provider | ✅ Installed | `session-store.ts` — `providerName: 'spawn'` |
| Tool subagent | ✅ Installed | `session-store.ts` — `maxDepth: 1`, foreground only |
| EdgeAgentPresets | ✅ Complete | `session-store.ts` — `resolve`, `mount`, `composedPreset`, `composeFrom` |
| Child shell binding | ✅ Automatic | `session-store.ts` — `agent/created` listener inherits parent shell |
| Short-tool exemption | ✅ Applied | `short-tool-pool.ts` — `LONG_TOOLS` set |
| Subagent typert | ✅ Registered | `session-store.ts` — `dsh-subagent/typert` |
| Session fork | Reuse | `forkSession()` — conversation branching, independent from delegation |

## Next Steps

> **Background Jobs (#100) unblocks continuable subagents.** Once `ctx.jobs` is available, `enableRunInBackground` and continuable mode can be enabled. The upstream `dsh-subagent` already supports these patterns; the Edge just needs the job registry.

> **Multi-level nesting** can be raised by changing `maxDepth` once the resource implications are understood within a single DO's execution budget.
