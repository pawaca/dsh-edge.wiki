# 子代理
一次性前台委派。在 0.13.0 中发布。

上游参考：[子代理](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subagent)

## 上游提供了什么

`SubagentRuntime`（`ctx.subagents`）允许 agent 将工作委派给子 agent。支持两种委派模式：

  - **一次性运行** — 父 agent 生成一个子 agent，执行一次并返回结构化输出。基于 provider：多个后端（spawn、fork、ACP）共存。
  - **可续跑的子代理** — 持久的子 session，有 FIFO 收件箱、冷恢复和生命周期管理。父 agent 可以跟进、中断或接收子 agent 的报告。

核心能力：深度限制委派、每个子 agent 的工具过滤、独立 persona、结构化输出 schema、树作用域取消、三级子代理枚举（活跃 → 缓存 → 持久化）。

## Edge 当前状态

**一次性委派已实现**（0.13.0）。上游 `SubagentRuntime`、`spawn-in-process` provider 和 `dsh-tool-subagent` 在 owner Durable Object 内原样挂载。

### 已实现

- LLM 可通过 `subagent` 工具委派聚焦的子任务。子 agent 在同一 cordis Context 内运行，与父代理共享工作区 VFS、Shell 后端和 LLM 适配器。
- 委派深度上限为一级（`maxDepth: 1`）。
- 子会话事件通过现有的 mux WebSocket 下行链路广播。上游 `dsh-client-ui-subagent` 血缘关系切换器在浏览器横幅中渲染。
- `EdgeAgentPresets` 实现了 `composedPreset()` 和 `composeFrom()`，子会话 header 记录正确的 preset，子代理的作用域链继承全局组合。
- 子代理 typert 已注册，浏览器的 `subagents/list` RPC 可用。
- `subagent` 工具豁免短工具池的 60 秒执行期限。子 Agent 调度的子工具仍正常通过工具池。
- 用户取消级联到子代理。取消原因携带可读消息。

### 尚未实现

- **可续跑的子代理** — 需要 `ctx.jobs`（Background Jobs #100）。目前仅一次性。
- **后台模式** — `enableRunInBackground: false`。模型等待子代理完成。
- **多级嵌套** — `maxDepth: 1`。子代理不能再委派。
- **每个子代理的模型选择** — 未启用。子代理继承父代理的 provider 和 model。

## 架构总结

| 组件 | 状态 | Edge 代码 |
|---|---|---|
| SubagentRuntime | ✅ 已安装 | `session-store.ts` — 上游插件，typert 已注册 |
| Spawn-in-process provider | ✅ 已安装 | `session-store.ts` — `providerName: 'spawn'` |
| Tool subagent | ✅ 已安装 | `session-store.ts` — `maxDepth: 1`，仅前台 |
| EdgeAgentPresets | ✅ 完整 | `session-store.ts` — `resolve`、`mount`、`composedPreset`、`composeFrom` |
| 子代理 Shell 绑定 | ✅ 自动 | `session-store.ts` — `agent/created` 监听器继承父 shell |
| 短工具豁免 | ✅ 已应用 | `short-tool-pool.ts` — `LONG_TOOLS` 集合 |
| 子代理 typert | ✅ 已注册 | `session-store.ts` — `dsh-subagent/typert` |
| Session 分叉 | 复用 | `forkSession()` — 对话分支，与委派独立 |

## 下一步

> **Background Jobs（#100）解锁可续跑的子代理。**一旦 `ctx.jobs` 可用，可启用 `enableRunInBackground` 和可续跑模式。上游 `dsh-subagent` 已支持这些模式；Edge 只需要任务注册表。

> **多级嵌套**可以在理解单个 DO 执行预算内的资源影响后，通过修改 `maxDepth` 提升。
