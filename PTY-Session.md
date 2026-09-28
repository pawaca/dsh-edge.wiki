# PTY Session
Not implemented ([#99](https://github.com/pawaca/dsh-edge/issues/99)). Upstream provides persistent interactive terminal sessions; Edge runs each bash command to completion, in just-bash or, since 0.18.0, in the Linux container.

Upstream reference: [PTY Session](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/terminal)

## What Upstream Provides

The persistent PTY subsystem manages interactive terminal sessions via `ctx.terminals` (`TerminalSessionService`). Key capabilities:

  - **Persistent shell sessions** — long-lived terminals that survive across tool calls, identified by `TerminalSessionId` with exclusive Agent ownership.
  - **Interactive I/O** — exclusive send operations with wait-reason detection (`stdin_read`, `inferred_idle`, `timeout`, `session_exit`), SIGINT delivery, scrollback pagination.
  - **Replaceable backend** — `TerminalBackend` interface; upstream uses `node-pty` for native PTY spawning.
  - **Output streaming** — bounded viewport deltas, truncation flags, and owner-visible snapshots. State stays process-local; model inputs persist through `tool/call` and `tool/result` events.

## Current Edge State

Not Implemented Edge does not install `TerminalSessionService` or any `TerminalBackend`. Command execution uses `createEdgeBashTool()`, backed by just-bash (a pure JS shell over the Computer workspace) and, on Container deployments (0.18.0, Workers Paid), by the Linux container for commands that need native programs. Both paths are non-interactive: each command runs to completion, returns output, and exits. No persistent shell state, no scrollback, no interactive input. Cancellation aborts the running command.

The system prompt tells the model this. Direct and Isolated deployments: *"The shell is just-bash (not Linux): it covers file and text work (...) but has no git, node, npm, python, network access, or background processes."* Container deployments: *"Each command runs to completion, so do not rely on background processes or servers."* See [Bash](Bash) for the full guidance.

## Cloudflare Enablers

| Product | Capability | Plan |
|---|---|---|
| Containers | Available since 0.18.0: a Linux container is attached to the instance DO on "+ Work on code projects" deployments and already runs bash commands through Computer's `computerd` (see [Subprocess](Subprocess)). The remaining work is a `TerminalBackend` on top of it — spawning PTY sessions inside the container and streaming I/O to the DO. Today the container only runs commands to completion. | Workers Paid |
| Computer (current) | Computer's `WorkerShellBackend` provides isolated just-bash execution. If Computer evolves to support persistent shell sessions or PTY, it could serve as a lighter-weight backend without the container. | Isolated: Workers Paid |

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| TerminalSessionService | Missing | Not installed |
| TerminalBackend | Missing | No backend provider |
| Interactive shell | Substitute | just-bash and, on Container deployments, the Linux container (non-interactive, per-command) |

## TODO

> **Build a Container-backed `TerminalBackend`.** The Linux container exists since 0.18.0, so the remaining work is the PTY layer: the container runs a PTY process, streams I/O to the DO, and the DO bridges to the browser. Open questions: how PTY sessions interact with the container's idle sleep and its 2-command concurrency limit, and whether `computerd` can host a PTY or a separate process is needed. Requires Workers Paid. The upstream `TerminalBackend` interface is designed for exactly this kind of replaceable provider.

> **Evaluate Computer persistent shell.** If Cloudflare's Computer product adds persistent shell session support (beyond one-shot command execution), it could serve as a lighter alternative to the container for PTY.
