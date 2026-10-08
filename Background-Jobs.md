# Background Jobs

Implemented in 0.14.0. Edge installs the upstream `LocalJobRegistry` for in-memory job lifecycle management, with model-facing tools for job control.

Upstream reference: [Background Jobs](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/jobs)

## What Upstream Provides

The jobs subsystem manages long-running producer work through `ctx.jobs` (JobRegistry). Producers own execution resources; the runtime owns identity, access control, and lifecycle state.

  - **JobRegistry** (`ctx.jobs`) — abstract service with atomic `start()`, caller-scoped `list()`, `get()`, consuming `read()`, non-consuming `readAt()`, `kill()`, bounded `wait()`, and a filtered `events` stream. `LocalJobRegistry` is the process-local implementation.
  - **Producer contract** — producers declare kind (`bash`, `subagent`), provide `cancel()` + `done` promise + optional `readOutput()` for streaming.
  - **Consumer view** — `JobSnapshot` projections with status lifecycle: `running` → `stopping` → `completed`/`killed`/`failed`.
  - **Controller attachment** — a producer can only start work while a controller serving the owner is attached via `attachController(name)`. Loading `dsh-tool-jobs` attaches one. An agent whose composition loads no controller cannot start background work.
  - **Job controller** (`ctx.jobController`, `@deepseek-ai/dsh-api-job-controller`, upstream 0.2.0) — the `job` Remote namespace the Web jobs panel reads: streamed `list` and `follow`, and `kill`. Before 0.2.0 the panel received `session/jobs` frames over the mux channel.

## Edge Implementation

### Job Registry (0.14.0, #163)

Edge installs `LocalJobRegistry` (`dsh-jobs-local`) with a concurrency cap of 3 active jobs per owner. The registry is process-local (in-memory); job state lives for the duration of the DO activation.

Model-facing job control tools (`dsh-tool-jobs`):
  - `job_output` — read the output of a completed or running job
  - `job_list` — list active and recent jobs
  - `job_kill` — cancel a running job

The client-side UI plugin `dsh-client-ui-jobs` renders job status panels and controls. Since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)) Edge mounts the upstream `JobController`, so the panel reads the registry through the `job` Remote namespace (streamed `list` and `follow`, `kill`) instead of `session/jobs` frames.

### Resident Agent Lifecycle (0.14.0, #165)

The `LocalJobRegistry` binds job ownership to the agent's cordis scope. Before 0.14.0-alpha.2, agents were disposed after each turn, which deleted all jobs at turn end. With the resident agent lifecycle, the agent stays alive in idle phase between turns — jobs persist until the agent is explicitly disposed (session deletion or DO shutdown).

### Subagent and Workflow Background Mode (0.14.0, #163)

From 0.14.0 to 0.23.x the subagent tool ran background children as jobs: `run_in_background: true` returned a job id, collected with `job_output` and cancelled with `job_kill`, under the 3-job cap. Since 0.24.0 background subagents are continuable subagents instead, not jobs: they return a subagent id, are continued with `send_message`, stopped with `interrupt_agent`, and bounded by `maxActiveSubagents` ([Subagent](Subagent)).

On Isolated deployments the upstream `workflow` tool also accepts `run_in_background: true` (its default `enableRunInBackground`), registering the run as an owned job ([Workflow](Workflow)).

### Stopping a running shell command (0.19.0, [#245](https://github.com/pawaca/dsh-edge/pull/245))

Shell commands are not background jobs: each runs to completion within its tool call. In Isolated mode the Worker shell answers only after a command finishes and its kill cannot always reach the process, so Stop used to wait for the whole command. A cancelled command now gets a 2-second grace after SIGINT, counted from cancellation; if it has not exited, the turn stops waiting and the bash result is marked `detached` (the command may still finish in the background). Cancelled tool calls report a readable "tool call aborted" error instead of `Error: [object Object]`.

## Limitations

  - **Process-local only** — job state is in-memory and does not survive DO eviction. No KV persistence for cold-session recovery.
  - **No Container delegation** — jobs (subagents and workflows) run inside the DO's isolate, subject to Workers CPU time limits (30s free, 30min paid). Since 0.18.0 the Linux container runs bash commands, but only within a tool call; there are no background shell jobs or long-lived processes.
  - **Concurrency cap** — 3 concurrent jobs per owner, hardcoded.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| LocalJobRegistry | Installed | `dsh-jobs-local`, 3-job concurrency cap |
| Job tools | Installed | `dsh-tool-jobs`: `job_output`, `job_list`, `job_kill` |
| Subagent background mode | Continuable (0.24.0) | Background subagents are continuable subagents, not jobs ([Subagent](Subagent)) |
| Workflow background mode | Enabled (Isolated) | Upstream `workflow` default |
| Resident agent lifecycle | Implemented | Jobs persist across turns via resident cordis scope |
| Job controller | Installed (0.19.0) | `dsh-api-job-controller`: the `job` Remote the panel reads |
| Client UI | Connected | `dsh-client-ui-jobs` renders job panels |
| KV persistence | Not implemented | Jobs lost on DO eviction |
| Container delegation | Not implemented | The container runs bash within a tool call only |
