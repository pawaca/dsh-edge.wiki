# 计划模式
上游计划模式协作功能在 Edge 中的适配状态。

上游参考：[Plan Mode](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/plan)

## 上游提供了什么

Plan Mode（`ctx.planMode`）是一个可选的逐 Agent 协作状态，在激活时向模型请求注入软引导。它提供：

  - **日志化状态** — `plan/mode` 事件记录激活/停用。这些事件只写入日志，不进入模型上下文。通过 `foldPlanMode()` 在 session 加载时恢复状态。
  - **策略提示词段** — 激活时，`plan:policy` 段注入系统提示词，包含部署配置的引导文本。
  - **退出工具 + 命令** — 注册 `exit_plan_mode` 工具和 `/plan` 斜杠命令供用户控制。
  - **待定选择** — 用户选择排队等待，在下一个 pre-step 边界追加，确保与其他 session 事件的一致排序。

Plan Mode 独立于 agent loop——是一个纯状态切换加提示词注入的副作用。

## 当前 Edge 状态

**已在 0.11.0 实现**（[#140](https://github.com/pawaca/dsh-edge/pull/140)，关闭 [#108](https://github.com/pawaca/dsh-edge/issues/108)）。上游 `@deepseek-ai/dsh-plan-mode@0.1.2-rc.1` 在 `session-store.ts` 中原样安装，位于用户提问接缝之后、`CommandRuntime` 之前：

```ts
await this.context.plugin(PlanModeController, { section: EDGE_PLAN_MODE_SECTION })
```

  - **`EDGE_PLAN_MODE_SECTION`**（`agent.ts`）是唯一的 Edge 自有代码：作为 `plan:policy` 段渲染的部署方引导文本。上游只接受这一个 `section` 字段，其他配置键会在加载时失败。
  - **`/plan`、`/plan <message>`、`/plan off`** 经上游 `CommandRuntime`（[#122](https://github.com/pawaca/dsh-edge/pull/122) 安装）执行；`commands/list` 现在返回 `plan`。
  - **`exit_plan_mode`** 注册在根 `ToolRuntime` 上，每个 Edge agent 都会挂载。它的评审通过 `ctx.userQuestions`（[#136](https://github.com/pawaca/dsh-edge/pull/136) 安装）发起，在浏览器中呈现为带 **Approve** 和 **Keep planning** 的 **Plan review** 问题卡片。
  - **客户端 UI** — `dsh-client-ui-plan` 从装配排除名单移出，进入已审核的启动图（0.11.0 共 44 个客户端插件）。它渲染 composer 中的计划状态标记和计划控件。
  - 只读的 agent preset 文档在其他工具旁列出了 `exit_plan_mode`。

### 已核实的包事实
已安装插件 inject `['tools', 'systemPrompt', 'sessionProjections']`（分别由 `ToolRuntime`、`SystemPrompt`、`SessionProjectionRegistry` 提供），通过 `ctx.inject(['commands'])` 惰性注册 `/plan`，并在模块顶层 import `@deepseek-ai/dsh-user-questions`，因此用户提问接缝是硬性前置。可选的 `./invariant` 导出依赖 Edge 未组合的 `dsh-invariants`，未加载。

### 行为说明
  - 计划模式只是引导而非强制：激活期间所有工具仍可调用。要强制只读需要上游的沙箱或审批策略。
  - 没有进行中的 turn 时进入计划模式立即生效（"Plan mode on."）；有 turn 进行中则从下一个被接受的 pre-step 起生效。
  - 批准评审后从下一步退出计划模式；关闭卡片不作答则模型等待用户的下一条消息。
  - 计划状态在 session 恢复或分叉时延续，与上游文档一致。

### Plan 要求
所有 plan — Plan Mode 只使用 session 事件和系统提示词段。不需要额外的 Cloudflare 产品。

## 架构总结

| 组件 | 状态 | Edge 代码 |
|---|---|---|
| `dsh-plan-mode` 插件 | ✅ 复用 | 一行带 `section` 的 `ctx.plugin()` 调用 |
| `plan:policy` 段 | ✅ 复用 | `agent.ts` 中的 `EDGE_PLAN_MODE_SECTION` 文本 |
| `/plan` 命令 | ✅ 复用 | 上游 `CommandRuntime` |
| `exit_plan_mode` 工具 + 评审卡片 | ✅ 复用 | 上游工具经 `ctx.userQuestions` |
| `dsh-client-ui-plan` | ✅ 复用 | 在 Web 装配中取消排除 |

## 历史

0.11.0 之前本页记录该插件未安装且阻塞于命令系统（#95、#103）。这两项已在 0.9.0 落地；真正剩下的前置是 `ctx.userQuestions`，0.11.0 提供了它。
