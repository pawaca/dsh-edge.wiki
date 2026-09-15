# 目标轮次驱动

上游自动目标延续驱动的 Edge 适配。

> 上游参考：[Goal](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/goal)

## 上游提供了什么

`dsh-goal-round-driver` 在无需人工干预的情况下自动延续活跃目标。当 Agent 空闲、目标处于活跃且已武装状态、轮次上限尚未耗尽时，驱动通过 `agent.followup()` 注入 `<goal_round>` 延续提示词，开启新一轮对话。

### 轮次生命周期

1. **预留** — Agent 空闲时，驱动为当前 `{ goalId, revision }` 预留 `roundsStarted + 1`。
2. **提示** — 将一个保留的 user 角色 `<goal_round>` 块加入队列，包含 JSON 引用的目标、轮次号和上限。
3. **准入** — `agent/pre-step` 在下游监听器前后双重校验声称的记录与当前目标是否一致，拒绝过期或竞争的提示。
4. **消费** — 仅已进入历史的带目标来源的 `user/message` 才递增 `roundsStarted`。过期预留不消耗上限。

### 何时停止延续

| 触发条件 | 效果 |
|---|---|
| 目标完成、暂停或阻塞 | 抑制延续 |
| 宿主发起暂停 | 中止正在运行的回合 |
| 回合结束时达到 max tokens | 停止，不消耗轮次 |
| 轮次上限耗尽 | 以 `round-limit` 代码记录阻塞 |
| 持久化写入失败 | 解除延续武装 |
| Agent 被取消 | 在下一个空闲点暂停目标；不自动重启 |
| 插件卸载 | 取消进行中的轮次，阻止后续轮次 |

### 恢复、Fork 或卸载后

驱动永远不会自行恢复工作。会话恢复或 fork 后，活跃目标保持解除武装状态，直到收到明确的人工授权恢复。

## Edge 做了什么改动

### 直接复用 — 上游插件，无 Edge 专有代码

`GoalRoundDriver` 作为零配置的 cordis 插件安装：

```typescript
import * as GoalRoundDriver from '@deepseek-ai/dsh-goal-round-driver'
await this.context.plugin(GoalRoundDriver)
```

无配置、无适配器、无补丁。驱动消费 `ctx.goals`（GoalService）和 Agent 收件箱——二者均已在 Edge 的 cordis 上下文中可用。

### 隐式依赖：`node:util` shim

上游 `dsh-goal-round-driver` 从 `node:util` 导入 `isDeepStrictEqual` 用于目标状态比较。Cloudflare Workers 不提供 `node:util`。Edge 通过构建时别名 `"node:util": "./src/edge-util-shim.ts"` 解决——与 `dsh-compaction-basic` 共享同一个 shim。此包无需额外操作。

## Edge 未改动的部分

- 轮次调度状态机（预留 → 准入 → 消费）
- 竞态防护（`agent/pre-step` 双重验证）
- 持久化检查点（排队前执行 `ctx.sessions.flush()`）
- 延续提示词的内容和格式
- 轮次上限执行及 `round-limit` 阻塞
- 恢复/fork 时的解除武装语义
- 失败关闭的拆卸流程（取消活跃工作 → 解除武装 → 等待静默）

## 性能特征

### 提示词开销

每个准入的轮次添加一个固定指令块加目标文本。后续请求重新发送保留的轮次直到压缩将其遮蔽。不创建新的 Agent 或会话前缀——所有工作留在同一个会话中。

### 空闲检测

驱动监听 `agent/status` 向空闲的转换。空闲时同步检查：目标是否活跃？延续是否已武装？上限是否未耗尽？若全部为是，等待持久化刷新、重新检查，然后将提示入队。刷新后重检模式可防止与并发目标变更或人工输入的竞态。

### 与压缩的交互

目标轮次在单个会话内扩展对话。随着轮次累积，Token 计量器的压力触发压缩——将较早的轮次用摘要替换。驱动不感知压缩；它仅观察目标状态和轮次计数。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| GoalRoundDriver | 直接复用 | 一行 `ctx.plugin()`（使用共享的 `node:util` shim） |
| 轮次状态机 | 直接复用 | 上游拥有所有调度逻辑 |
| 延续提示词 | 直接复用 | 上游 `src/prompt.ts` |
| 竞态防护 | 直接复用 | 上游 `agent/pre-step` 监听器 |

**关键观察**：目标轮次驱动是一项纯上游能力。它需要 GoalService 和 Agent 收件箱——Edge 均通过上游 cordis 插件提供。驱动本身无配置、无 Edge 专有代码路径。
