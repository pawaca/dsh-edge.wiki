# Goal Subsystem

Edge adaptation of the upstream same-session goal tracking system.

> Upstream reference: [Goal subsystem documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/goal)

## What Upstream Provides

The goal subsystem lets the model create a persistent objective for the current session and autonomously continue working across multiple turns until the objective is achieved or blocked. It consists of three server-side plugins and one client-side plugin:

- **GoalService** (`ctx.goals`) — state management: create, edit, pause, resume, complete, block, clear. All mutations commit as `goal/change` session events.
- **ToolGoal** — registers three model-facing tools (`create_goal`, `get_goal`, `update_goal`) and a system prompt policy section.
- **GoalRoundDriver** — listens for turn endings; when a goal is active and armed, injects a continuation prompt via `agent.followup()` to start a new turn automatically.
- **dsh-client-ui-goal** — renders the GoalBar in the input dock and goal change nodes in the conversation view.

All goal state is event-sourced: the `goal/change` events in the session log are the single source of truth. GoalService reconstructs its in-memory state by folding these events.

## What Edge Changed

### Direct Reuse — Server-side plugins

All three server-side plugins are installed as-is with zero modification:

- `ctx.plugin(GoalService)`
- `ctx.plugin(ToolGoal)`
- `ctx.plugin(GoalRoundDriver)`

The model tools, system prompt injection, continuation logic, and state management are entirely upstream code.

### Direct Reuse — Client-side plugin

`dsh-client-ui-goal` is included in the assembled 33-plugin client bundle. GoalBar rendering, edit/pause/clear controls, and goal change conversation nodes are upstream UI.

### Transport Bridge — Projection push

GoalService registers a `'goal'` projection definition in `SessionProjectionRegistry`. Upstream clients read this directly from memory. Edge captures projection changes via `onChanged` and delivers them to the browser as `session/projection` WebSocket frames. This is part of the generic projection bridge — not goal-specific code.

### Transport Bridge — Typert RPC routing

GoalBar's edit/pause/clear buttons call `ctx.remote.goals.edit()` etc., which send Typert RPC requests. Edge routes these through `TypertGatewayService`, which discovers GoalService's `@Remote`-decorated methods via SRC reflection. This is part of the generic Typert gateway — not goal-specific code.

### Transport Bridge — Cold-session projection cache

After a Durable Object restart, no live agent exists, so the projection registry has no state. Edge writes projection snapshots to DO KV storage on `turn/end` and `goal/change` events. Cold session history reads from this cache so the GoalBar appears without agent reactivation.

## What Edge Did NOT Change

- Goal lifecycle (phases, transitions, revision tracking)
- Tool definitions and their parameter schemas
- System prompt goal policy
- GoalRoundDriver continuation logic
- GoalBar UI component behavior
- `goal/change` event format and semantics
- Authority checks (direct-human requirement for create, goal-round authority for complete/blocked)

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| GoalService | Direct Reuse | One `ctx.plugin()` call |
| ToolGoal | Direct Reuse | One `ctx.plugin()` call |
| GoalRoundDriver | Direct Reuse | One `ctx.plugin()` call |
| Goal UI | Direct Reuse | Included in client assembly |
| Projection push | Transport Bridge | Generic — covers all projections |
| RPC routing | Transport Bridge | Generic — covers all Typert remotes |
| Cold-session cache | Transport Bridge | DO KV write/read (~15 lines) |

**Key observation**: Goal required zero business-logic code in Edge. Every Edge-owned line is transport or storage — projection delivery, RPC routing, and KV caching. All three bridges are generic infrastructure that also serves non-goal projections and non-goal Typert remotes.
