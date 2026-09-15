# Goal Round Driver

Edge adaptation of the upstream automatic goal continuation driver.

> Upstream reference: [Goal](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/goal)

## What Upstream Provides

`dsh-goal-round-driver` automatically continues an active goal without human intervention. When the agent reaches idle, the goal is active and armed, and the round cap has not been reached, the driver queues a `<goal_round>` continuation prompt via `agent.followup()`. This starts a new turn toward the objective.

### Round lifecycle

1. **Reservation** — at agent idle, the driver reserves `roundsStarted + 1` for the current `{ goalId, revision }`.
2. **Prompt** — one retained user-role `<goal_round>` block is queued, naming the JSON-quoted objective, round number, and cap.
3. **Admission** — `agent/pre-step` verifies the claimed record against the current goal before and after downstream listeners, rejecting stale or competing prompts.
4. **Consumption** — only an entered `user/message` with a goal source increments `roundsStarted`. Stale reservations do not consume the cap.

### When continuation stops

| Trigger | Effect |
|---|---|
| Goal completed, paused, or blocked | Suppresses continuation |
| Host-initiated pause | Aborts the running turn |
| Max tokens on turn end | Stops without consuming round |
| Round cap exhausted | Records blocker with code `round-limit` |
| Durability write failure | Disarms continuation |
| Agent cancelled | Pauses goal at next idle; never auto-restarts |
| Plugin unloads | Cancels in-flight round, prevents future rounds |

### After resume, fork, or unload

The driver never revives work on its own. After session resume or fork, an active goal stays disarmed until explicit human-authorized resume.

## What Edge Changed

### Direct Reuse — upstream plugin, no Edge-specific code

`GoalRoundDriver` is installed as a zero-config cordis plugin:

```typescript
import * as GoalRoundDriver from '@deepseek-ai/dsh-goal-round-driver'
await this.context.plugin(GoalRoundDriver)
```

No configuration, no adapter, no patches. The driver consumes `ctx.goals` (GoalService) and the agent inbox — both already available in the Edge cordis context.

### Implicit dependency: `node:util` shim

The upstream `dsh-goal-round-driver` imports `isDeepStrictEqual` from `node:util` for goal-state comparison. Cloudflare Workers do not provide `node:util`. Edge resolves this through the build-time alias `"node:util": "./src/edge-util-shim.ts"` — the same shim that `dsh-compaction-basic` uses. No separate action is needed for this package; the shim is shared.

## What Edge Did NOT Change

- Round scheduling state machine (reservation → admission → consumption)
- Race fences (`agent/pre-step` dual verification)
- Durability checkpoint (`ctx.sessions.flush()` before queuing)
- Continuation prompt content and format
- Round cap enforcement and `round-limit` blocker
- Resume/fork disarm semantics
- Fail-closed teardown (cancel active work → disarm → await quiescence)

## Performance Characteristics

### Prompt overhead

Each admitted round adds one fixed instruction block plus the objective text. Later requests resend retained rounds until compaction shadows them. No fresh agent or session prefix is created — all work stays in the same session.

### Idle detection

The driver listens for `agent/status` transitions to idle. At idle it synchronously checks: is a goal active? Is continuation armed? Is the cap not exhausted? If all yes, it awaits a durability flush, rechecks, and queues the prompt. The flush-then-recheck pattern prevents races with concurrent goal mutations or human input.

### Interaction with compaction

Goal rounds extend the conversation within a single session. As rounds accumulate, the token meter's pressure triggers compaction — which shadows older rounds with summaries. The driver is unaware of compaction; it only observes the goal state and round count.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| GoalRoundDriver | Direct Reuse | One `ctx.plugin()` call (uses shared `node:util` shim) |
| Round state machine | Direct Reuse | Upstream owns all scheduling |
| Continuation prompt | Direct Reuse | Upstream `src/prompt.ts` |
| Race fences | Direct Reuse | Upstream `agent/pre-step` listener |

**Key observation**: The goal round driver is a pure upstream capability. It requires the GoalService and agent inbox — both of which Edge provides through upstream cordis plugins. The driver itself has no configuration and no Edge-specific code path.
