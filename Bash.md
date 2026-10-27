# Bash Execution
Edge replaces upstream's native shell with just-bash, a pure JavaScript shell running against Cloudflare Computer's workspace. Since 0.18.0, deployments with the Linux container also route commands that need native programs to a real Linux shell.

Upstream reference: [Shell Executor documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/shell)

## What Upstream Provides

Upstream's bash tool spawns a real shell process via `node:child_process`. The model sends a command string, the host executes it as a child process with full Linux capabilities — native binaries (`git`, `python`, `cargo`), pipes, background processes, signals, and environment variables. Output is streamed back. The tool is registered through the standard `ctx.tools` pipeline.

## What Edge Changed

### Replacement just-bash replaces native shell

Cloudflare Workers cannot spawn child processes. Edge's lightweight shell is **just-bash** (v3.4.2), a pure JavaScript shell that runs in a V8 isolate. It provides built-in implementations of common commands:

  - **File operations**: `cat`, `ls`, `mkdir`, `rm`, `cp`, `mv`, `touch`, `head`, `tail`
  - **Text processing**: `grep`, `rg`, `sed`, `awk`, `sort`, `wc`, `xargs`, `diff`
  - **Search**: `find` with glob and regex support
  - **Archives**: `tar`, `gzip`, `gunzip`, `zcat`
  - **Custom commands** (Direct backend): `git`, `assets`, `artifacts`. The `git` command has no configured git client, so real git only works in the Linux container.

All file operations run against Cloudflare Computer's workspace, not a real Linux filesystem. It has no network access and no background processes.

### Three execution tiers

| Tier | Backend | How it works | Plan |
|---|---|---|---|
| Direct | `DirectShellBackend` | just-bash runs in-process inside the Durable Object. Simplest path — no Worker-to-Worker communication. | Free ("Research and write") |
| Isolated | `WorkerShellBackend` | just-bash runs in a separate Dynamic Worker via the Worker Loader (`LOADER`) binding. Shell execution is isolated from the DO's memory. | Workers Paid ("+ Analyze data and split big jobs") |
| Container | `WorkerShellBackend` + `CloudflareContainerBackend` | The Isolated just-bash shell plus a Linux container attached to the DO (added in 0.18.0). Each command is routed to one of them. | Workers Paid ("+ Work on code projects") |

The backends are selected from the deployment's bindings: a `LOADER` binding selects `WorkerShellBackend`, otherwise `DirectShellBackend`; a Container deployment registers the container backend beside the lightweight shell. The container itself is described on [Subprocess](Subprocess).

### Per-command routing (Container deployments)

Added in 0.18.0 ([#221](https://github.com/pawaca/dsh-edge/pull/221), [#223](https://github.com/pawaca/dsh-edge/pull/223), [#224](https://github.com/pawaca/dsh-edge/pull/224)). File and text work stays in the lightweight shell, which answers in milliseconds at no extra cost. A command that starts a program the lightweight shell does not provide (git, node, npm, python3, curl, ...) or that the classifier cannot see through (`eval`, `source`, `case`, the home directory, ...) runs in the container.

  - **Fallback**: a command the lightweight shell could not run (`command not found`, a sandboxed feature, a missing native codec, a path outside `/workspace`) reruns in the container when it changed no files, and the result carries `retriedFromLight`. If it had already changed files it is not rerun; the result carries `lightShellMiss` and tells the model to check the workspace and retry with `linux: true`. The rerun shares the original command's timeout.
  - **`linux` parameter**: on Container deployments the bash tool gains an optional `linux: true` argument that forces the container.
  - **Result fields**: `runtime` (`light` or `container`), `queuedMs` (time spent waiting for one of the container's 2 command slots), `retriedFromLight`, `lightShellMiss`.
  - **Result text**: notes on where the command ran (container, fallback, queue time, a cancelled command still finishing) come before the `[exit code: N]` marker, which is always the last line, as in upstream. The Web client reads the status only from the last line; before 0.26.1 ([#306](https://github.com/pawaca/dsh-edge/pull/306)) container failures showed as succeeded.
  - **Known limit**: symlinks that point outside `/workspace` are out of scope for routing.

### Routing policy setting

Runtime settings ([#227](https://github.com/pawaca/dsh-edge/pull/227), [#228](https://github.com/pawaca/dsh-edge/pull/228)) live in the settings namespace `edge-runtime` and are edited on the DSH Edge settings page (API: `GET`/`PUT /api/runtime`):

| Setting | Values | Default |
|---|---|---|
| `bashRouting` | `auto` (route per command, with fallback), `light` (always the lightweight shell, no rerun), `container` (always the container) | `auto` |
| `containerSleepMinutes` | `5`, `10`, `30` | `10` |

Routing is read per command, so a change applies to the next command without a restart. Deployments without a container always use the lightweight shell.

### Non-UTF-8 output

Fixed in 0.18.0 ([#233](https://github.com/pawaca/dsh-edge/pull/233)): output is decoded like a terminal. Bytes that are not UTF-8 (a GBK page, a binary file, `head -c` cutting a multibyte character) become U+FFFD instead of failing the whole command.

### Output past the cap

Since 0.29.0 ([#345](https://github.com/pawaca/dsh-edge/issues/345), [#369](https://github.com/pawaca/dsh-edge/pull/369)) a command keeps running when its output passes the cap, as upstream `bash-local` does. Each stream keeps its last 64,000 bytes inline and saves the whole stream to `/workspace/.spill/bash-<execution>.<stream>.txt`, up to 16 MiB per stream (upstream allows 64 MiB; since 0.31.0 the daily sweep frees a deleted spill's bytes once unused for a day, [#358](https://github.com/pawaca/dsh-edge/issues/358)). Memory stays at the tail plus a 1 MiB write queue per stream, because reading the output waits while the spill is written; output under the cap writes nothing. The result has upstream's layout: stdout, a `[stderr]` section, `[output truncated; full output: <path>]` per stream, `[timed out after Nms]`, and `[exit code: N]` last; the terminal card shows the working directory. A `timeoutMs` above the ceiling is lowered to it, as upstream clamps it.

  - **Lightweight shell**: just-bash returns a command's output whole, so it still stops a command whose output passes 8 MiB (exit 126, `[stopped: …]`).
  - **Container**: since 0.31.0 ([#384](https://github.com/pawaca/dsh-edge/pull/384), closes [#373](https://github.com/pawaca/dsh-edge/issues/373)) the container runs computerd 0.7.0, which carries upstream [cloudflare/computer#260](https://github.com/cloudflare/computer/pull/260). A command finishes once both output pipes close, or 250 ms (`exitDrainMs`) after its shell exits when a background job started with `&` still holds them; output the job writes afterwards is dropped and the container keeps running. computerd 0.3.1 ended a command on its process's exit and threw `append after exit` on output that arrived later, which stopped the container: on Cloudflare a burst of a few hundred KB usually failed this way. Measured on staging: `seq 1 60000` returns with exit code 0, and a background job writing 200,000 lines after its shell exits leaves the same container running.

### Shell settings card

Since 0.29.0 ([#370](https://github.com/pawaca/dsh-edge/pull/370)) Settings → Built-in plugins → Settings shows upstream's Shell card. It edits the `bash-sandbox` namespace, which the Edge registers for its own bash: the command timeout (default `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS`, at most `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS`) and the output cap per stream (64,000 bytes by default, 1 KiB to 1 MiB, because each stream holds it in memory). Both are read per command, in both shells and the HTTP exec route.

### Harness shell variables

Since 0.27.0 ([#311](https://github.com/pawaca/dsh-edge/pull/311)) the Edge mounts upstream `dsh-shell-env` with `dshHome: '/.dsh'` and passes its `collect(exec)` result as `env` on every bash route (lightweight shell, forced light, container, and the light-miss rerun), as upstream `dsh-tool-bash` does. Commands see `DSH_SHELL=1`, `DSH_SESSION_ID`, and `DSH_HOME=/.dsh`. `collect()` returns only its fixed keys and keys a contributor declares (each must start with `DSH_`); it never reads the Worker's environment, so `DEEPSEEK_API_KEY`, `DSH_EDGE_ACCESS_KEY`, and other bindings cannot reach a command. Since upstream 0.2.1 each command also starts in the session's current [working directory](Working-Directory).

### System prompt disclosure

Since 0.18.0 ([#236](https://github.com/pawaca/dsh-edge/pull/236)) the persona prefix describes what the deployment's shell can do (`edgeSystemPrompt` in `agent.ts`):

  - **Direct and Isolated**: *"The shell is just-bash (not Linux): it covers file and text work (ls, cat, grep, rg, sed, awk, find, sort, diff, tar, gzip and similar) but has no git, node, npm, python, network access, or background processes. When a task needs those, say so plainly: the instance owner can add "Work on code projects" by rerunning the dsh-edge installer."*
  - **Container**: commands start in just-bash; a command that needs git, node, npm, python3, other native programs, or the network runs automatically in a Linux container (Debian), and `linux: true` forces it. The container starts on demand and sleeps when idle, so its first command after a pause can take several seconds. Both shells share `/workspace`, the only place that persists. Each command runs to completion, so the model should not rely on background processes or servers.

At the upstream bash guidance position (`edgeBashGuidance`) the model is told to check the `[exit code: N]` marker on every result and that `timeoutMs` is at most the deployment's ceiling. Container deployments also get `EDGE_CONTAINER_WEB_GUIDANCE`: read web pages with `web_fetch` rather than `curl`, and treat `curl` output as untrusted data.

## What Edge Did NOT Change

  - Tool registration mechanism (`ctx.tools.register()`)
  - Tool execution pipeline (pre-execute, guards, around-dispatch, post-execute)
  - Core output schema (command, output, exitCode, outputTruncated); Container deployments add optional routing fields

## Limitations vs Upstream

| Capability | Upstream | Edge (Direct / Isolated) | Edge (Container) |
|---|---|---|---|
| Native binaries | ✅ `git`, `python`, `node`, etc. | ❌ Only just-bash built-in commands | ✅ git, node 22, npm, python3, and packages installed from the network |
| Background processes | ✅ `&amp;`, `nohup` | ❌ Not supported | ⚠️ Each command runs to completion; the model is told not to rely on background processes or servers |
| Pipes to external programs | ✅ `cmd1 | cmd2` with any binary | ⚠️ Pipes work between built-in commands only | ✅ In the container |
| Environment variables | ✅ Full `env` | ⚠️ Limited set, no persistent `export` | ✅ Linux environment within each command |
| Signals | ✅ `SIGTERM`, `SIGKILL` | ⚠️ AbortController-based cancellation | ⚠️ AbortController-based cancellation |
| Filesystem | ✅ Real Linux FS | ⚠️ Computer workspace — persistent in `/workspace`, nothing else | ⚠️ Debian filesystem; only `/workspace` persists |
| Network | ✅ | ❌ | ✅ No Edge credentials in the container |

## Performance Characteristics

**Output limit**: since 0.29.0, 64,000 bytes per stream inline (the Shell card's cap) and up to 16 MiB per stream in a spill file; the lightweight shell stops a command past 8 MiB. Before 0.29.0 a command stopped at 64 KiB.

**Timeout**: Default 120 seconds, configurable via `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS` (max also 120s by default, configurable via `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS`).

**Execution model**: on Container deployments with `auto` routing, lightweight-shell commands run one at a time so a routing miss can be attributed to the right command. In the container at most 2 commands run at once across all sessions and subagents; later ones wait for a slot within their timeout. A sleeping container wakes in about 5 seconds.

**Security**: the Direct backend runs just-bash with `executionLimitProfile: 'hardened'` and `defenseInDepth: { enabled: 'auto' }`. The container has internet access but no Edge credentials.

## Architecture Summary

| Component | Category | Upstream |
|---|---|---|
| just-bash shell | Replace | `node:child_process` |
| DirectShellBackend | Replace | Local process spawning |
| WorkerShellBackend | Replace | Isolated subprocess |
| CloudflareContainerBackend + routing | Replace | Native Linux shell (0.18.0, Paid) |
| Tool registration | Reuse | `ctx.tools.register()` |

> **Key observation**: Bash is the most heavily adapted tool in Edge. The execution engine is replaced — a pure JS interpreter on every deployment, plus a Linux container behind per-command routing on Container deployments. The model-facing interface stays upstream's: same tool name, parameters, and output format, with an optional `linux` flag and routing fields on Container deployments. The model adapts its behavior based on the tier-specific system prompt.
