# Goal 子系统

上游同会话目标追踪系统在 Edge 中的适配。

> 上游参考：[Goal 子系统文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/goal)

## 上游提供了什么

目标子系统让模型为当前会话创建一个持久目标，并跨多轮自主工作直到目标达成或受阻。它由三个服务端插件和一个客户端插件组成：

- **GoalService**（`ctx.goals`）— 状态管理：创建、编辑、暂停、恢复、完成、阻塞、清除。所有变更作为 `goal/change` 会话事件提交。
- **ToolGoal** — 注册三个模型工具（`create_goal`、`get_goal`、`update_goal`）和系统提示词策略段。
- **GoalRoundDriver** — 监听 turn 结束；当目标处于 active 且 armed 状态时，通过 `agent.followup()` 注入续跑提示，自动开始新 turn。
- **dsh-client-ui-goal** — 在输入区渲染 GoalBar，在会话视图中渲染目标变更节点。

所有目标状态都是事件溯源的：session 日志中的 `goal/change` 事件是唯一的 source of truth。GoalService 通过折叠这些事件重建内存状态。

## Edge 改了什么

### 直接复用 — 服务端插件

三个服务端插件全部原封不动安装，零修改：

- `ctx.plugin(GoalService)`
- `ctx.plugin(ToolGoal)`
- `ctx.plugin(GoalRoundDriver)`

模型工具、系统提示词注入、续跑逻辑和状态管理完全是上游代码。

### 直接复用 — 客户端插件

`dsh-client-ui-goal` 包含在组装的 33 个客户端插件中。GoalBar 渲染、编辑/暂停/清除控件和目标变更会话节点都是上游 UI。

### 传输桥 — 投影推送

GoalService 在 `SessionProjectionRegistry` 中注册了 `'goal'` 投影定义。上游客户端直接从内存读取。Edge 通过 `onChanged` 捕获投影变更，以 `session/projection` WebSocket 帧推送给浏览器。这是通用投影桥的一部分——不是 goal 专属代码。

### 传输桥 — Typert RPC 路由

GoalBar 的编辑/暂停/清除按钮调用 `ctx.remote.goals.edit()` 等方法，发送 Typert RPC 请求。Edge 通过 `TypertGatewayService` 路由这些请求，后者通过 SRC 反射发现 GoalService 的 `@Remote` 装饰方法。这是通用 Typert 网关的一部分——不是 goal 专属代码。

### 传输桥 — 冷会话投影缓存

Durable Object 重启后没有活跃的 agent，投影注册表没有状态。Edge 在 `turn/end` 和 `goal/change` 事件时将投影快照写入 DO KV 存储。冷会话历史从此缓存读取，GoalBar 无需重新激活 agent 即可显示。

## Edge 没有改什么

- 目标生命周期（阶段、转换、revision 追踪）
- 工具定义及其参数 schema
- 系统提示词目标策略
- GoalRoundDriver 续跑逻辑
- GoalBar UI 组件行为
- `goal/change` 事件格式和语义
- 权限检查（create 需要 direct-human，complete/blocked 需要 goal-round 授权）

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| GoalService | 直接复用 | 一行 `ctx.plugin()` 调用 |
| ToolGoal | 直接复用 | 一行 `ctx.plugin()` 调用 |
| GoalRoundDriver | 直接复用 | 一行 `ctx.plugin()` 调用 |
| Goal UI | 直接复用 | 包含在客户端组装中 |
| 投影推送 | 传输桥 | 通用——覆盖所有投影 |
| RPC 路由 | 传输桥 | 通用——覆盖所有 Typert remote |
| 冷会话缓存 | 传输桥 | DO KV 读写（约 15 行） |

**关键观察**：Goal 在 Edge 中需要零业务逻辑代码。每一行 Edge 拥有的代码都是传输或存储——投影推送、RPC 路由和 KV 缓存。这三个桥都是通用基础设施，同时服务于非 goal 的投影和非 goal 的 Typert remote。
