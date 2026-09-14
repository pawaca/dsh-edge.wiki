# 工具调用超时
上游协作式工具调用超时策略在 Edge 中的适配。

上游参考: [Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)（超时插件挂载在 `tools/execute` 瀑布流上）

## 上游提供的能力

`dsh-tool-call-timeout-policy` 为工具调用提供可配置的协作式时间限制。它是一个 `tools/execute` 瀑布流监听器：

  - 从注册表读取被调用工具声明的 `timeoutMs`：`ctx.tools.get(exec.name, exec.agent)?.timeoutMs`。
  - 使用 `deadline(exec.signal, timeoutMs, TOOL_TIMEOUT)` 生成融合信号，替换到 `exec` 上用于分发。
  - `next()` 完成后，在 `finally` 中恢复调用方的原始信号，使 `tools/post-execute` 监听器不会看到派生信号。
  - 当截止时间触发且下游取消完成时，将结果替换为结构化错误：`isError: true`，内容 `Error: tool call timed out after <ms>ms`，错误信息 `{ name: 'ToolTimeoutError', code: 'TOOL_TIMEOUT' }`。

未在 `ToolDefinition` 上声明 `timeoutMs` 的工具完全不受影响——没有注册表级别的默认值。内置的 `bash`、`read`、`write`、`edit` 工具不声明限制。`web_search` 和 `web_fetch` 的限制来自 `dsh-tool-web` 的 `fetchTimeoutMs` / `searchTimeoutMs` 设置（默认 30,000 ms）。

该插件本身无需配置——它是一个零配置 Cordis 插件，读取每个工具自身的时间预算。

### 协作语义

截止时间仅通过 `exec.signal` 通知，无法强制终止工具。忽略或缓慢处理取消的工具会让调用方持续等待，直到其结束才会产生超时结果。这是刻意的设计选择：该插件在不要求工具支持即时终止的前提下实施时间限制。

## Edge 的适配

### 直接复用 TimeoutPolicy 插件

`dsh-tool-call-timeout-policy` 通过 `web-search.ts` 中的一行 `ctx.plugin(TimeoutPolicy)` 直接安装，与 web 搜索工具在同一文件中注册。无 Edge 特有代码，无配置覆盖。

### Edge 工具的超时情况

| 工具 | 超时 | 来源 |
|---|---|---|
| `web_search` | 30,000 ms（默认） | `dsh-tool-web` 的 `searchTimeoutMs` 设置 |
| `web_fetch` | 30,000 ms（默认） | `dsh-tool-web` 的 `fetchTimeoutMs` 设置 |
| `bash` | 无（该策略不适用） | Edge 使用 `workspace.ts` 中自有的 `commandDeadline()` |
| `read` / `write` / `edit` / `read_image` | 无 | `dsh-tool-fs` 未声明超时 |
| `skill` | 无 | `dsh-tool-skill` 未声明超时 |
| `ask_user_question` | 无 | `dsh-tool-ask-user` 未声明超时 |

Edge 的 `bash` 工具有自己的超时机制，通过 `commandDeadline()` 和 `executeWorkspaceCommand()` 实现，由 `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS` / `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS` 环境变量配置（默认 120,000 ms）。这与上游超时策略相互独立——它使用基于 `performance.now()` 的计时器，而非 `dsh-timeout` 的 deadline 库。

## Edge 未修改的部分

  - 截止时间设置和信号替换机制
  - `TOOL_TIMEOUT` 错误码和结构化结果格式
  - 协作式取消语义（无强制终止）
  - 从 `ToolDefinition.timeoutMs` 读取每个工具的时间预算
  - 与其他 `tools/execute` 包装器的组合方式（Cordis 注册顺序决定语义）

## 架构概要

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| TimeoutPolicy 插件 | **直接复用** | `web-search.ts` 中一行 `ctx.plugin()` |
| Bash 命令超时 | **独立机制** | `workspace.ts` 中的 `commandDeadline()` |
| Web 工具超时 | **直接复用** | 上游 `dsh-tool-web` 默认设置 |

> **关键观察**：上游超时策略在 Edge 中原样运行。bash 工具的独立超时机制先于该插件存在，解决的是不同问题（shell 命令截止时间 vs 工具调用预算），两者共存互不冲突。
