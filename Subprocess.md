# Subprocess
Implemented in 0.18.0 through the Linux container ([#98](https://github.com/pawaca/dsh-edge/issues/98)): on Workers Paid, the "+ Work on code projects" capability lets the model run native programs (git, node, npm, python3) through the bash tool. The upstream `dsh-subprocess` seam itself is still not installed.

Upstream reference: [Subprocess](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subprocess)

## What Upstream Provides

The subprocess subsystem (`ctx.subprocess`) manages child process execution with explicit I/O dispositions, resource limits, and tree-scoped termination. It consists of:

  - **Service Definition** (`dsh-subprocess`) — the capability seam: `spawn()`, `spawnTerminal()`, executable resolution, managed `DSH_*` environment namespace.
  - **Service Provider** (`dsh-subprocess-local`) — the Node.js implementation using `node:child_process`.

Key design: the seam applies no defaults — every I/O disposition (pipe/inherit/collect), limit, and directory is explicit. Termination is tree-scoped: SIGTERM → grace period → SIGKILL across the entire process tree. `waitForExit()` observes all descendants before returning.

## Edge Current State

Neither `dsh-subprocess` nor `dsh-subprocess-local` is installed, and no plugin provides `ctx.subprocess`. Edge's runtime catalog (`runtime-provider.ts`) reserves a `subprocess` capability layer, but no provider serves it.

Native programs are reached a different way: **the bash tool is routed to a Linux container**. Added in 0.18.0 ([#217](https://github.com/pawaca/dsh-edge/pull/217), [#218](https://github.com/pawaca/dsh-edge/pull/218), [#219](https://github.com/pawaca/dsh-edge/pull/219), [#226](https://github.com/pawaca/dsh-edge/pull/226)):

  - **Container**: a Cloudflare Container attached to the instance's Durable Object (`basic` instance type, one instance), operated through `@cloudflare/computer`'s `CloudflareContainerBackend`. The image `docker.io/pawaca/dsh-edge-computer:<version>` is Debian with git, node 22, npm, python3, ripgrep, curl, jq, make, and archive tools (bzip2, xz, zstd, zip, unzip); every release publishes the matching image.
  - **Files**: workspace files stay in the Durable Object. The Computer daemon (`computerd`) inside the container mounts them at `/workspace`, so stopping or replacing the container loses no files. Only `/workspace` persists.
  - **Credentials and network**: the container has internet access (for package managers and git) but receives no Edge credentials.
  - **Lifecycle**: the container starts on the first command that needs it and sleeps after an idle window (default 10 minutes; 5, 10, or 30 in Settings). The next Linux command wakes it in about 5 seconds. **Sleep now** stops it unless a command is running.
  - **Concurrency**: at most 2 commands run in the container at once; every session and subagent shares it, and later commands wait for a slot (the wait is reported as `queuedMs`).

**Per-command routing** ([#221](https://github.com/pawaca/dsh-edge/pull/221), [#223](https://github.com/pawaca/dsh-edge/pull/223), [#224](https://github.com/pawaca/dsh-edge/pull/224)): every command starts in the lightweight shell (just-bash) unless it needs a program only Linux has, in which case it runs in the container. A command the lightweight shell could not run is rerun in the container (`retriedFromLight`) when it changed no files; if it had already changed files, it is reported as `lightShellMiss` instead. The rerun shares the command's original timeout. See [Bash](Bash) for the routing policy and the tool's `linux` parameter.

Deployments without the container (Free/Direct, Paid/Isolated) keep just-bash only and cannot run compiled binaries, language runtimes, package managers, or build tools.

## Cloudflare Enablers

| Product | Capability | Plan Required |
|---|---|---|
| **Cloudflare Containers** | Used since 0.18.0 for the "+ Work on code projects" capability: a Linux container attached to the instance Durable Object, reached by bash routing. | Workers Paid |
| Cloudflare Computer | Provides Edge's workspace, the backend interface just-bash plugs into (Edge's own `DirectShellBackend`, Computer's `WorkerShellBackend`), and the Container backend plus `computerd` that runs commands in the container. Since 0.31.0 both are 0.7.0, and the Edge uses the platform-scheduled `LegacyContainerBackend`: Computer's newer `ContainerBackend` needs the `durable_object` scheduling policy, which requires a new Durable Object class and would leave every instance's storage behind ([#385](https://github.com/pawaca/dsh-edge/issues/385)). | Free (included) |

**Why not the upstream seam**: the model-facing surface upstream uses for native programs is the bash tool, not `ctx.subprocess`. Routing bash commands to the container gives the model real Linux programs without a `ContainerSubprocessProvider`. The container runs each command to completion; it does not expose `spawn()`, `spawnTerminal()`, long-lived processes, or tree-scoped termination to other plugins.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| SubprocessService (`ctx.subprocess`) | Missing | Not installed |
| just-bash shell | Replace | Lightweight shell on every deployment |
| Container execution | Replace | Implemented in 0.18.0 — `CloudflareContainerBackend`, reached by bash routing (Paid, "+ Work on code projects") |

> **Key observation**: Edge closes the practical subprocess gap without installing the subprocess seam. Native programs run in a Linux container behind the bash tool, while file and text work stays in the lightweight shell. Upstream plugins that call `ctx.subprocess` directly still have no provider on Edge.

## TODO

> **Remaining gap: the upstream seam is unserved.** Features that need `spawn()`/`spawnTerminal()` or long-lived processes — [PTY Session](PTY-Session) ([#99](https://github.com/pawaca/dsh-edge/issues/99)) and [LSP Navigation](LSP-Navigation) ([#101](https://github.com/pawaca/dsh-edge/issues/101)) — would build on the existing container rather than on a new runtime.
