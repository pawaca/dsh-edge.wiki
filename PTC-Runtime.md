# PTC Runtime

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.
The programmatic tool calling (PTC) runtime, called the code runtime before upstream 0.2.0. Implemented in 0.17.0 for the Isolated (Dynamic Worker) runtime ([#211](https://github.com/pawaca/dsh-edge/pull/211), [#212](https://github.com/pawaca/dsh-edge/pull/212)): TypeScript programs behind the `run_code` tool. Since 0.18.0 `run_code` is offered only in the opt-in PTC mode preset ([#235](https://github.com/pawaca/dsh-edge/pull/235)). Since 0.19.0 it follows the upstream 0.2.0 rename to `ctx.ptcRuntime` ([#244](https://github.com/pawaca/dsh-edge/pull/244)).

Upstream reference: [PTC runtime documentation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/ptc-runtime)

## What Upstream Provides

The PTC runtime is an optional capability seam that executes programs written by models, capturing output and return values. It is independent of the agent loop's main trunk.

  - **PtcRuntime** (`ctx.ptcRuntime`, `@deepseek-ai/dsh-ptc-runtime`) — abstract service with a language descriptor and an isolation label. A run takes two steps: `resolve(request)` validates the caller's `PtcRunRequest` (program, bindings, optional `cwd`, `timeoutMs`, sandbox policy) and applies the provider's defaults, then `run(spec)` executes the completed `PtcRunSpec`. Before 0.2.0 this was `ctx.codeRuntime` with a single `run(request)`.
  - **Programs** run as async function bodies with top-level `await` and `return`. Host functions are exposed as global namespace objects (e.g., `tools.search()`).
  - **Failure classification**: exception, timeout, abort, worker-exit (OOM), invalid-output (non-JSON), output-limit.
  - **Binding safety**: namespace names treated as untrusted input, prototype pollution prevented, all parameters/returns must be lossless JSON.

## Current Edge Status

Implemented (Isolated only, `language: 'typescript'`, `isolation: 'dynamic-worker'`). Edge provides `ctx.ptcRuntime` with an Edge-owned subclass of the upstream `PtcRuntime`, `src/edge-code-runtime.ts`, on deployments with a Worker Loader. It substitutes for `@deepseek-ai/dsh-ptc-runtime-node`. Direct deployments mount no PTC runtime.

Its `resolve` runs every program in `/workspace` under the deployment's wall-clock ceiling. It declares no per-run budget, so `run_code` does not offer upstream 0.2.0's `timeoutMs`, and an explicit `timeoutMs` passed to the runtime is refused rather than silently replaced by the ceiling.

Since 0.30.0 ([#376](https://github.com/pawaca/dsh-edge/pull/376), closes [#352](https://github.com/pawaca/dsh-edge/issues/352)) the runtime supplies upstream's `executionInstructions`, so `run_code`'s description tells the model this environment as upstream's Node runtime describes its own: each call runs in a fresh isolate with no file system, network, process, environment, Node APIs, or imports (`tools.*` is the only I/O), within the limits below (200 tool calls, 2 MiB per tool result, 1 MiB of output, 300 seconds, 30 seconds of CPU).

In 0.35.0 the tool registry and executors are separate plugins:

- Edge mounts the native executor globally; the default preset is Standard mode (`standard`).
- `EdgeAgentPresets.join` mounts the PTC executor once in the PTC Agent scope, with `maxParallelSubCalls: 4`. The nearest scoped executor supplies `run_code` and its SDK. It denies `workflow` and `ralph`. Only Worker Loader deployments offer this preset.
- The preset is chosen before a Session's first turn. Historical 0.17.0 Sessions continue in Standard mode and retain their recorded `run_code` history.
- The 0.17.0 `both` mode and the later `presentAs('ptc')` composition are historical interfaces, not the current selection mechanism.

### Why an Edge runtime

The published Node runtime (`dsh-ptc-runtime-node`, formerly `dsh-code-runtime-worker-thread`) compiles programs with `new AsyncFunction`, strips types with `node:module.stripTypeScriptTypes`, and isolates them in Node Workers. workerd has none of those.

### Architecture

- **Types:** stripped on the host with sucrase, which keeps line numbers. The program is wrapped as the body of a module function and parsed before loading. A strip or parse failure is an `exception` that never loads an isolate. Unlike upstream, sucrase also accepts non-erasable syntax such as `enum`.
- **Isolate:** one Dynamic Worker per run, with no outbound network and a `cpuMs` limit. Binding namespaces have a null prototype. Each namespace gets its error class (for example `ToolCallError` with `toolName`), and a five-level `console` shim is provided.
- **Bridge:** an `RpcTarget` exposing only `call` and `log`. Binding calls look members up as own properties, re-enter the async context of the `run_code` call, and snapshot arguments and results as lossless JSON. Console output travels as one ordered chain that the outcome waits for.
- **Nested calls:** each one is an ordinary tool dispatch, so approval and spill still apply, and each writes `tool/ptc-dispatch-start` / `tool/ptc-dispatch` session events.

### Limits

| Limit | Value |
|---|---|
| Isolate CPU (`cpuMs`) | 30 s; enforced by the Cloudflare runtime, not by local workerd |
| Wall clock | 5 min |
| Binding calls per run | 200 |
| Concurrent nested calls | 4 (`maxParallelSubCalls`) |
| Arguments per call | 256 KiB |
| Result per call | 2 MiB |
| Outer output (logs plus value or diagnostic) | 1 MiB |
| Program source | 256 K characters |

### Failure taxonomy

| Kind | Cause |
|---|---|
| `exception` | The program throws, or strip/parse fails |
| `timeout` | Wall ceiling or CPU limit |
| `abort` | Signal or disposal |
| `worker-exit` | The isolate fails to start or dies |
| `invalid-output` | The completion is not lossless JSON |
| `output-limit` | The output ledger is exceeded |

### Python and other languages

`run_code` remains TypeScript-only. Since 0.18.0 a deployment with the Linux container ("+ Work on code projects") has `python3`, node and other Linux programs, reached through the `bash` tool rather than `run_code` (see [Bash](Bash)). The Container provider issue ([#98](https://github.com/pawaca/dsh-edge/issues/98)) is closed.
