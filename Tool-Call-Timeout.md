# Tool Call Timeout
Edge adaptation of the upstream cooperative tool-call timeout policy.

Upstream reference: [Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools) (the timeout plugin hooks into the `tools/execute` waterfall)

## What Upstream Provides

`dsh-tool-call-timeout-policy` gives tool calls their configured cooperative time limits. It is a single `tools/execute` waterfall listener that:

  - Reads the dispatched tool's declared `timeoutMs` from the registry via `ctx.tools.get(exec.name, exec.agent)?.timeoutMs`.
  - Arms a `deadline(exec.signal, timeoutMs, TOOL_TIMEOUT)` fused signal and swaps it onto `exec` for dispatch.
  - After `next()` settles, restores the caller's original signal so `tools/post-execute` listeners never see the derived signal.
  - When the deadline fires and downstream cancellation settles, replaces the result with a structured error: `isError: true`, content `Error: tool call timed out after <ms>ms`, error info `{ name: 'ToolTimeoutError', code: 'TOOL_TIMEOUT' }`.

Tools that do not declare `timeoutMs` on their `ToolDefinition` are completely untouched — there is no registry-wide default. The shipped `bash`, `read`, `write`, and `edit` tools declare no limit. The `web_search` and `web_fetch` tools get their limits from `dsh-tool-web`'s `fetchTimeoutMs` / `searchTimeoutMs` settings (default 30,000 ms).

The plugin has no configuration of its own — it is a zero-config Cordis plugin that reads each tool's own budget.

### Cooperative semantics

The deadline only notifies via `exec.signal`; it cannot hard-kill a tool. A tool that ignores or slowly handles cancellation keeps the caller waiting and produces no timeout result until it settles. This is a deliberate design choice: the plugin enforces time limits without requiring tools to support instant termination.

## What Edge Changed

### Direct Reuse TimeoutPolicy plugin

`dsh-tool-call-timeout-policy` is installed as-is via one `ctx.plugin(TimeoutPolicy)` call in `web-search.ts` — the same file that installs the web search tool. No Edge-specific code, no configuration overrides.

### Which Edge tools have timeouts

| Tool | Timeout | Source |
|---|---|---|
| `web_search` | 30,000 ms (default) | `dsh-tool-web` `searchTimeoutMs` setting |
| `web_fetch` | 30,000 ms (default) | `dsh-tool-web` `fetchTimeoutMs` setting |
| `bash` | None (policy does not apply) | Edge uses its own `commandDeadline()` in `workspace.ts` |
| `read` / `write` / `edit` / `read_image` | None | No timeout declared by `dsh-tool-fs` |
| `skill` | None | No timeout declared by `dsh-tool-skill` |
| `ask_user_question` | None | No timeout declared by `dsh-tool-ask-user` |

The Edge `bash` tool has its own timeout mechanism via `commandDeadline()` and `executeWorkspaceCommand()`, configured through `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS` / `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS` environment variables (default 120,000 ms). This is separate from the upstream timeout policy — it uses a performance.now()-based timer, not the `dsh-timeout` deadline library.

## What Edge Did NOT Change

  - Deadline arming and signal-swap mechanism
  - `TOOL_TIMEOUT` error code and structured result format
  - Cooperative cancellation semantics (no hard-kill)
  - Per-tool budget sourcing from `ToolDefinition.timeoutMs`
  - Composition with other `tools/execute` wrappers (Cordis registration order)

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| TimeoutPolicy plugin | **Direct reuse** | One `ctx.plugin()` call in `web-search.ts` |
| Bash command timeout | **Separate mechanism** | `commandDeadline()` in `workspace.ts` |
| Web tool timeouts | **Direct reuse** | Upstream `dsh-tool-web` default settings |

> **Key observation**: The upstream timeout policy runs unmodified in Edge. The bash tool's separate timeout mechanism predates this plugin and solves a different problem (shell command deadlines vs tool-call budgets), so both coexist without conflict.
