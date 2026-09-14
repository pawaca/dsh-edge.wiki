# Background Jobs

Implemented in 0.14.0. Edge installs the upstream `LocalJobRegistry` for in-memory job lifecycle management, with model-facing tools for job control.

Upstream reference: [Background Jobs](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/jobs)

## What Upstream Provides

The jobs subsystem manages long-running producer work through `ctx.jobs` (JobRegistry). Producers own execution resources; the runtime owns identity, access control, and lifecycle state.

  - **JobRegistry** (`ctx.jobs`) — abstract service with `start()`, `list()`, `get()`, `read()`, `kill()`, `wait()`. `LocalJobRegistry` is the process-local implementation.
  - **Producer contract** — producers declare kind (`bash`, `subagent`), provide `cancel()` + `done` promise + optional `readOutput()` for streaming.
  - **Consumer view** — `JobSnapshot` projections with status lifecycle: `running` → `stopping` → `completed`/`killed`/`failed`.
  - **Controller attachment** — a producer can only start work while a controller serving the owner is attached via `attachController(name)`. Loading `dsh-tool-jobs` attaches one. An agent whose composition loads no controller cannot start background work.
  - **Session integration** — the apiproxy subscribes to `onJobsChanged` and broadcasts `session/jobs` frames over the mux channel.

## Edge Implementation

### Job Registry (0.14.0, #163)

Edge installs `LocalJobRegistry` (`dsh-jobs-local`) with a concurrency cap of 3 active jobs per owner. The registry is process-local (in-memory); job state lives for the duration of the DO activation.

Model-facing job control tools (`dsh-tool-jobs`):
  - `job_output` — read the output of a completed or running job
  - `job_list` — list active and recent jobs
  - `job_kill` — cancel a running job

The client-side UI plugin `dsh-client-ui-jobs` renders job status panels and controls, connected to the server-side registry via `session/jobs` frames.

### Resident Agent Lifecycle (0.14.0, #165)

The `LocalJobRegistry` binds job ownership to the agent's cordis scope. Before 0.14.0-alpha.2, agents were disposed after each turn, which deleted all jobs at turn end. With the resident agent lifecycle, the agent stays alive in idle phase between turns — jobs persist until the agent is explicitly disposed (session deletion or DO shutdown).

### Subagent Background Mode (0.14.0, #163)

The subagent tool has `enableRunInBackground` enabled. The model can dispatch a subagent with `run_in_background: true` to get a job id immediately and continue working on other tasks. When the child finishes, the parent receives a completion notice. The model collects results with `job_output` and cancels with `job_kill`. The concurrency cap rejects a 4th concurrent job.

## Limitations

  - **Process-local only** — job state is in-memory and does not survive DO eviction. No KV persistence for cold-session recovery.
  - **No Container delegation** — all jobs run inside the DO's isolate, subject to Workers CPU time limits (30s free, 30min paid). Long-running jobs requiring real processes are not supported.
  - **Concurrency cap** — 3 concurrent jobs per owner, hardcoded.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| LocalJobRegistry | Installed | `dsh-jobs-local`, 3-job concurrency cap |
| Job tools | Installed | `dsh-tool-jobs`: `job_output`, `job_list`, `job_kill` |
| Subagent background mode | Enabled | `enableRunInBackground` on the subagent tool |
| Resident agent lifecycle | Implemented | Jobs persist across turns via resident cordis scope |
| Client UI | Connected | `dsh-client-ui-jobs` renders job panels |
| KV persistence | Not implemented | Jobs lost on DO eviction |
| Container delegation | Not implemented | Requires Cloudflare Containers (paid) |
