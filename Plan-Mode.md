# Plan Mode
Edge adaptation status of the upstream plan mode collaboration feature.

Upstream reference: [Plan Mode](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/plan)

## What Upstream Provides

Plan Mode (`ctx.planMode`) is an optional per-agent collaboration state that injects soft guidance into model requests while active. It provides:

  - **Logged state** — `plan/mode` events record activation/deactivation. These are logged but never enter the model transcript. State recovers through `foldPlanMode()` on session load.
  - **Policy prompt section** — when active, a `plan:policy` section is injected into the system prompt with deployment-configured guidance text.
  - **Exit tool + command** — registers `exit_plan_mode` tool and `/plan` slash command for user control.
  - **Pending selection** — user selections are queued and appended at the next pre-step boundary, ensuring consistent ordering with other session events.

Plan Mode is independent of the agent loop — it's a pure state toggle with a prompt-injection side effect.

## Current Edge Status

**Implemented in 0.11.0** ([#140](https://github.com/pawaca/dsh-edge/pull/140), closes [#108](https://github.com/pawaca/dsh-edge/issues/108)). Upstream `@deepseek-ai/dsh-plan-mode@0.1.2-rc.1` is installed as-is in `session-store.ts`, right after the user-questions seam and before `CommandRuntime`:

```ts
await this.context.plugin(PlanModeController, { section: EDGE_PLAN_MODE_SECTION })
```

  - **`EDGE_PLAN_MODE_SECTION`** (`agent.ts`) is the only Edge-owned code: the deployment guidance rendered as the `plan:policy` section. Upstream requires exactly this one `section` field; any other config key fails at load.
  - **`/plan`, `/plan <message>`, `/plan off`** run through the upstream `CommandRuntime` (installed in [#122](https://github.com/pawaca/dsh-edge/pull/122)); `commands/list` now returns `plan`.
  - **`exit_plan_mode`** is registered on the root `ToolRuntime`, so every Edge agent mounts it. Its review asks `ctx.userQuestions` (installed in [#136](https://github.com/pawaca/dsh-edge/pull/136)) and reaches the browser as a **Plan review** question card with **Approve** and **Keep planning**.
  - **Client UI** — `dsh-client-ui-plan` left the assembly exclusion list and joined the reviewed boot graph (44 client plugins in 0.11.0). It renders the plan status chip and the plan control in the composer.
  - The read-only agent preset document lists `exit_plan_mode` beside the other tools.

### Verified package facts
The installed plugin injects `['tools', 'systemPrompt', 'sessionProjections']` (all served by `ToolRuntime`, `SystemPrompt`, and `SessionProjectionRegistry`), registers `/plan` lazily through `ctx.inject(['commands'])`, and imports `@deepseek-ai/dsh-user-questions` at module level, so the user-questions seam is a hard prerequisite. The optional `./invariant` export needs `dsh-invariants`, which Edge does not compose, and is not loaded.

### Behavior notes
  - Plan mode is guidance, not enforcement: every tool stays callable while it is active. Enforced read-only behavior would need upstream sandbox or approval policies.
  - Entering plan mode with no turn in flight commits immediately ("Plan mode on."); with a turn in flight it applies from the next accepted pre-step.
  - Approving the review leaves plan mode from the next step; closing the card without answering leaves the model waiting for the user's next message.
  - Plan state carries over when a session resumes or forks, as upstream documents.

### Plan requirements
All plans — Plan Mode uses only session events and system prompt sections. No additional Cloudflare products required.

## Architecture Summary

| Component | Status | Edge Code |
|---|---|---|
| `dsh-plan-mode` plugin | ✅ Reuse | One `ctx.plugin()` call with `section` |
| `plan:policy` section | ✅ Reuse | `EDGE_PLAN_MODE_SECTION` text in `agent.ts` |
| `/plan` command | ✅ Reuse | Upstream `CommandRuntime` |
| `exit_plan_mode` tool + review card | ✅ Reuse | Upstream tool over `ctx.userQuestions` |
| `dsh-client-ui-plan` | ✅ Reuse | Un-excluded in the Web assembly |

## History

Before 0.11.0 this page listed the plugin as not installed and blocked on the command system (#95, #103). Those landed in 0.9.0; the real remaining prerequisite was `ctx.userQuestions`, which 0.11.0 provides.
