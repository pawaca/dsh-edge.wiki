# 命令
上游斜线命令注册和执行系统在 Edge 中的适配。

上游参考：[Commands](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/commands)

## 上游提供了什么

命令子系统（`dsh-commands`）支持针对特定 agent 直接执行插件注册的斜线命令，不创建模型消息：

  - **CommandRegistry** — 插件注册命名命令，包含 handler、描述和可选的输入描述符（提示文本、图片支持）。命令可以是全局的或 agent 作用域的。
  - **执行流程** — `parseCommand()` 解析斜线前缀，注册表验证输入和图片准入，生命周期事件（`command/run`、`command/done`）包裹 handler 调用，结果直接渲染到 UI，不经过模型。
  - **发现** — 适配器查询注册表获取 `CommandDescriptor`。`commands/change` 事件在命令注册或注销时通知客户端。

## 当前 Edge 状态：已实现

在 [#122](https://github.com/pawaca/dsh-edge/pull/122) 中合入。上游 `CommandRuntime`（`dsh-commands`）已作为 cordis 插件安装：

  - **CommandRuntime**（`ctx.commands`）— 安装在 `AgentRegistry` 之后（提供 `agent` lookup）。带 `@Remote` 装饰的 `list()` 和 `execute()` 方法由 `TypertGatewayService` 自动路由。
  - **TYPERT 已注册** — `commands/list` 和 `commands/execute` RPC 端点由 Typert 网关服务，替换了之前的手写桩。
  - **`handleEdgeRemote` 桩已删除** — 整个 `edge-remotes.ts` 文件已删除。代码库中不再有手写 RPC 桩。
  - **客户端 UI** — `dsh-client-ui-commands`（Web 客户端包中的插件之一）在 composer 中渲染 `/` 命令菜单，查询实时 `CommandRuntime` 目录。

当前没有注册任何 Edge 自有命令。0.11.0 起上游 `dsh-plan-mode` 插件通过 `ctx.inject(['commands'])` 注册 `/plan`（`/plan`、`/plan <message>`、`/plan off`）；见[计划模式](Plan-Mode-zh)。自 0.22.0 起（[#279](https://github.com/pawaca/dsh-edge/pull/279)），上游 `dsh-command-compact` 注册 `/compact`（见[压缩](Compaction-zh)），`dsh-command-goal` 注册 `/goal`（见[目标](Goal-zh)；自 [#280](https://github.com/pawaca/dsh-edge/pull/280) 起其轮次在 Edge turn 内运行），0.27.0 起上游 `dsh-command-feedback` 注册 `/feedback`（[#310](https://github.com/pawaca/dsh-edge/pull/310)；由于 Workers 无法保留 Harness 主目录中的文件，其匿名用户 id 回退为随机 UUID，见[消息反馈](Message-Feedback-zh)），`dsh-session-log-export` 注册 `/export`（[#318](https://github.com/pawaca/dsh-edge/pull/318)；下载本身由 Edge 实现，见[会话持久化](Session-Persistence-zh)），所以 `commands/list` 返回 `compact`、`export`、`feedback`、`goal` 和 `plan`。任何插件调用 `ctx.commands.register(...)` 都会让其命令出现在客户端 `/` 菜单中并可执行。

## 与技能的关系

在当前上游版本（0.1.1-rc.2）中，composer 里通过 `/name` 调用技能**不**走命令系统。`ToolSkill` 通过 `agent/pre-step` hook 独立于 `CommandRuntime` 处理 `/name` 手势。没有上游包桥接 skills → commands。

客户端 `/` 菜单同时显示命令候选项（来自 `ui-commands`，底层 `commands/list`）和技能候选项（来自 `ui-skill`，底层 `skills.list`）。它们作为不同优先级的独立输入触发源共存。

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| CommandRuntime（服务端） | 复用 | ✅ 已安装，TYPERT 已注册 |
| 客户端 UI（`ui-commands`） | 复用 | ✅ 渲染命令菜单 |
| `commands/list` RPC | Typert 网关 | ✅ 自动路由（桩已删除） |
| `commands/execute` RPC | Typert 网关 | ✅ 自动路由 |

## TODO

> ([#123](https://github.com/pawaca/dsh-edge/issues/123)) **注册技能管理斜杠命令。**通过 `ctx.commands.register()` 注册 `/skill-create`、`/skill-list`、`/skill-delete` 作为 Edge 自有命令。宿主命令契约没有交互式输入（`CommandInputDescriptor` 为 `{ hint, images? }`，结果只有 `success | error`），因此 `/skill-create` 的内容来自 `rawInput`；`/skill-delete` 的确认可以通过 `ctx.userQuestions`（0.11.0 起可用）发起。
