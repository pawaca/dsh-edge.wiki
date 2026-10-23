# Workflow
Implemented in 0.17.0 for the Isolated (Dynamic Worker) runtime ([#210](https://github.com/pawaca/dsh-edge/pull/210), [#212](https://github.com/pawaca/dsh-edge/pull/212)). Direct deployments do not offer it.

Upstream reference: [Workflow](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/workflow)

## What Upstream Provides

The workflow subsystem enables models to write and execute orchestration scripts that spawn sub-agents in parallel. It has three components:

  - **WorkflowEngine** (`ctx.workflowEngine`) — executes scripts in a Node.js worker thread, one worker per run. Provides `agent()`, `parallel()`, `pipeline()`, and `phase()` primitives.
  - **WorkflowWorkerThread** (`dsh-workflow-worker-thread`) — the Node.js `worker_threads` execution backend.
  - **ToolWorkflow** (`dsh-tool-workflow`) — the model-facing tool that accepts a script body and manages run lifecycle.

Scripts return structured results. Fatal errors (schema violations, limit breaches) throw immediately; non-fatal failures (child agent errors) map to `null` in combinators. Persistent `tool-workflow/run-start` and `tool-workflow/run-end` events are written to the parent session log.

## Current Edge Status

Implemented (Isolated only). Edge installs `dsh-workflow` (the seam) and `dsh-tool-workflow` (the model-facing `workflow` tool). It provides `ctx.workflowEngine` with an Edge-owned engine, `src/edge-workflow-engine.ts`, instead of `dsh-workflow-worker-thread`.

Since 0.18.0 ([#235](https://github.com/pawaca/dsh-edge/pull/235)) `workflow` is offered in the default Standard mode preset (`standard`) on Isolated deployments. As upstream, the PTC mode preset (`ptc`) denies `workflow`, because its sessions orchestrate through `run_code` (see [PTC Runtime](PTC-Runtime)).

### ralph

Since 0.29.0 ([#363](https://github.com/pawaca/dsh-edge/issues/363), [#365](https://github.com/pawaca/dsh-edge/pull/365)) the Isolated build also mounts upstream `dsh-tool-ralph`. `ralph` runs a foreground loop of fresh `subagent` children toward one objective, each round handing only a bounded report to the next, until a child reports completion or a blocker. It runs on this engine, so a run is capped at 100 rounds (`WORKFLOW_MAX_TOTAL_AGENTS`; upstream defaults to 256). As upstream, its prompt reserves it for an explicit request, and the PTC mode preset denies it as it denies `workflow`.

### Why an Edge engine

The upstream engine runs each script in a Node `worker_threads` worker through `node:vm`. workerd provides neither, and it rejects every runtime code-generation path: `eval`, `new Function`, and `WebAssembly.compile` from bytes. An in-Durable-Object interpreter was prototyped and dropped, because it shared the DO's realm and a script could mutate host builtins.

### Architecture

| Piece | Where | Role |
|---|---|---|
| Script isolate | One Dynamic Worker per run (`env.LOADER.load`) | Runs the script as the body of a module function, with `globalOutbound: null` and a Worker Loader `cpuMs` limit |
| Script runtime | Inside the isolate (`src/edge-workflow-runtime.ts`) | `agent()`, `parallel()`, `pipeline()`, `phase()`, `log()` with the upstream fatal-vs-`null` semantics |
| Bridge | `RpcTarget` passed to the isolate's entrypoint | Exposes only `agent`, `phase` and `log`; each call re-enters the async context of the `workflow` tool call |
| Host run | Durable Object (`EdgeWorkflowRun`) | Validation, caps, concurrency slots, child start/dispose, `workflow/*` event pairing, result materialization |

Every bridge path is bounded in both count and bytes. The isolate checks first, and the host re-checks as the authority. Cancelling the turn disposes the isolate and cancels the children.

### Limits

| Limit | Value |
|---|---|
| Isolate CPU (`cpuMs`) | 30 s; enforced by the Cloudflare runtime, not by local workerd |
| Concurrent children | 4 (below the Workers six-connection limit) |
| Children per run | 100 |
| Items per `parallel()` / `pipeline()` | 1,024 |
| `agent()` request | 256 KiB |
| Child result sent back to the script | 2 MiB |
| Script result | 1 MiB |
| `phase()` / `log()` | 64 in flight, 4,096 characters each, 1,000 events per run |

### Cost

The recorder persists `tool-workflow/run-start`, `agent-start`, `agent-end` and `run-end`. `log` and `phase` are not persisted. A 6-child run measured locally wrote about 135 session-event rows in batched writes: about one write batch per child on the parent session and about four per child session. The 100-child cap bounds one run at roughly 2.4k rows.

### Differences from upstream

- Real isolation and a CPU limit instead of `vm` timeouts. Native builtins (regex backtracking, large allocations) are covered too.
- Offered only where the Dynamic Worker provider is available, and only in Standard mode.
- `agentsStarted` counts accepted calls, per the seam contract.
