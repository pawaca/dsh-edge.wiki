# Code Runtime
Implemented in 0.17.0 for the Isolated (Dynamic Worker) runtime ([#211](https://github.com/pawaca/dsh-edge/pull/211), [#212](https://github.com/pawaca/dsh-edge/pull/212)): TypeScript programs behind the `run_code` tool. Multi-language execution is planned with the Container provider.

Upstream reference: [Code Runtime](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/code-runtime)

## What Upstream Provides

The code runtime is an optional capability seam that executes programs written by models, capturing output and return values. It is independent of the agent loop's main trunk.

  - **CodeRuntime** (`ctx.codeRuntime`) — abstract service with `run(request)` method, language descriptor (`'typescript'` or `'python'`), and isolation label (`'worker-thread'`, `'process'`, or `'container'`).
  - **Programs** run as async function bodies with top-level `await` and `return`. Host functions are exposed as global namespace objects (e.g., `tools.search()`).
  - **Failure classification**: exception, timeout, abort, worker-exit (OOM), invalid-output (non-JSON), output-limit.
  - **Binding safety**: namespace names treated as untrusted input, prototype pollution prevented, all parameters/returns must be lossless JSON.

## Current Edge Status

Implemented (Isolated only, `language: 'typescript'`, `isolation: 'dynamic-worker'`). Edge provides `ctx.codeRuntime` with an Edge-owned runtime, `src/edge-code-runtime.ts`. Where it is mounted, `ToolRuntime` runs in PTC mode `both`, so the model gets `run_code` alongside the native tools, plus a generated tool SDK section in the prompt. Direct deployments keep `native` mode and mount no code runtime.

### Why an Edge runtime

The published `dsh-code-runtime-worker-thread` compiles programs with `new AsyncFunction`, strips types with `node:module.stripTypeScriptTypes`, and isolates them in Node Workers. workerd has none of those.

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

### Next

Python and other languages need a Linux runtime. This is tracked with the Container provider work ([#98](https://github.com/pawaca/dsh-edge/issues/98)).
