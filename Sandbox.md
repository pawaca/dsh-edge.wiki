# Sandbox
Edge adaptation of the upstream process sandbox and file-effect policy system.

Upstream reference: [Sandbox](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/sandbox)

## What Upstream Provides

The sandbox subsystem wraps subprocess arguments in file-effect policies. It operates at three layers:

  - **dsh-sandbox** — abstract seam defining `ctx.sandbox.confine(argv, policy)` and the escalation vocabulary. Three file-effect modes: read-only, workspace-write, danger-full-access.
  - **dsh-sandbox-local** — platform-specific implementations: Linux bwrap/Landlock, macOS Seatbelt, Windows ACL tokens.
  - **Consumers** — `dsh-bash-sandbox` and `dsh-pwsh-sandbox` wrap shell commands through the sandbox before execution.

The sandbox also provides `canonicalPath()` (resolves symlinks via `node:fs.realpathSync`) and `writableRoots()` (computes allowed write directories including `os.tmpdir()`).

## What Edge Changed

### No longer patched
Edge used to patch `dsh-sandbox` to remove its `node:fs` (`realpathSync`) and `node:os` (`tmpdir`) imports. That patch was dropped with the upstream 0.1.2-rc.1 baseline upgrade ([#125](https://github.com/pawaca/dsh-edge/pull/125)), and no `dsh-sandbox` patch exists in the current patch set. The package is still a dependency (upstream `dsh-fs`, `dsh-tool-fs`, and `dsh-subagent` import it) and loads unmodified in the Worker, which runs with the `nodejs_compat` flag. Edge's own code never calls `canonicalPath()` or `writableRoots()`.

### No sandbox service installed
Edge does not install the `ctx.sandbox` service or any sandbox backend (`dsh-sandbox-local`), nor the `dsh-bash-sandbox` consumer.

`EdgeFileSystem` reports `sandboxMode` as `undefined`, indicating no sandbox enforcement. The one sandbox-shaped value Edge provides is a private `sandboxPolicy` of `{ workspaceRoot: '/workspace' }`, given only to the workspace-files controller in an isolated context so it knows the fallback workspace root; it is deliberately not advertised to other plugins as a process-confinement policy.

### Confinement by runtime
Confinement comes from the runtime a command runs in, not from `ctx.sandbox`:

  - **Lightweight shell** (every deployment): just-bash runs in a V8 isolate — in the Durable Object (Direct) or a Dynamic Worker (Isolated) — with no native processes and no filesystem beyond the Computer workspace.
  - **Linux container** (0.18.0, "+ Work on code projects"): native programs run inside a Cloudflare Container attached to the instance Durable Object. The container receives no Edge credentials, has direct internet access, and sees workspace files that stay in the Durable Object and are mounted at `/workspace`; everything else in the container is its own and does not persist. No per-command file-effect policy is applied inside the container: a command can write anywhere the container's own filesystem allows.

## What Edge Did NOT Change

  - The sandbox escalation vocabulary and approval choreography
  - The `SandboxPolicy` resolution chain
  - The `ConfinedArgv` result classification (denial signatures, runner failure rules)

## Security Model Comparison

| Aspect | Upstream (Node.js) | Edge (lightweight shell) | Edge (Linux container) |
|---|---|---|---|
| Process isolation | bwrap/Landlock/Seatbelt/ACL per command | V8 isolate — no native processes | Container boundary around all commands |
| Filesystem scope | File-effect policy per subprocess | Computer workspace only | Container filesystem; only `/workspace` is shared with the Durable Object and persists |
| Write restriction | Configurable per-command via sandbox modes | All writes go through the workspace | No per-command policy inside the container |
| Network and credentials | Host process environment | No network command | Internet access, no Edge credentials |
| Symlink resolution | `realpathSync.native()` | Not resolved by a sandbox | Real Linux symlinks; those pointing outside `/workspace` are out of scope for bash routing |

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| dsh-sandbox seam | Dependency, unpatched | Loaded by upstream fs/subagent packages; patch removed in #125 |
| Sandbox service | Not installed | V8 isolate (lightweight shell) or container boundary (Linux container) |
| EdgeFileSystem.sandboxMode | Override | Returns `undefined` — no process-level sandbox |

> 
  **Key observation**: The upstream sandbox exists to confine native subprocesses. Since 0.18.0 Edge does run native programs, but in a Linux container that is itself the boundary: it holds no Edge credentials and shares only `/workspace` with the Durable Object. The `ctx.sandbox` seam remains unserved, so upstream file-effect modes (read-only, workspace-write) are not applied to container commands.

## TODO

> 
  **Evaluate Container-level file-effect policies.** With the Linux container in place (0.18.0, [#98](https://github.com/pawaca/dsh-edge/issues/98)), a Container-aware sandbox backend could apply upstream `ctx.sandbox.confine()` file-effect modes to container commands.
