# 用户交互
上游用户提问和确认系统在 Edge 中的适配。

上游参考：[用户交互](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/user-questions)

## 上游提供了什么

用户交互子系统（`ctx.userQuestions`）允许 agent 在工具或权限插件需要人类批准时暂停执行并请求输入。

  - **提问协议** — 结构化问题，带稳定 ID、可选多选、自由文本"其他"选项，以及展示意图（如 `plan-review` 用于计划审批）。
  - **回答者 waterfall** — `ctx.userQuestions.ask()` 是 Agent 作用域的 cordis waterfall；宿主的 `dsh-api-remotes` 入口和 `dsh-api-gateway` 把它作为 `user-questions/request` 事件转发给已连接的浏览器，并通过网关自有的 `$events/result` 端点结算。
  - **回答契约** — 响应携带所选选项标签和可选自定义文本，按问题 ID 索引。多选允许自定义文本与选项并存；单选时自定义文本覆盖选项。
  - **错误分类** — `UserQuestionError` 的 `EMPTY_QUESTIONS`、`NO_PROVIDER`、`ASK_CANCELLED`、`CALLER_NOT_LIVE` 等 code。

此能力供 `ask_user_question` 工具、计划模式的评审退出，以及任何需要人类确认的插件使用。

## 当前 Edge 状态

### 已在 0.11.0 实现

[#136](https://github.com/pawaca/dsh-edge/pull/136)（关闭 [#107](https://github.com/pawaca/dsh-edge/issues/107)）按 0.1.2-rc.1 发布版原样安装上游包：

  - **`dsh-user-questions`** — `UserQuestionService` 提供 `ctx.userQuestions`、校验、取消语义和错误类。安装在 `AgentRegistry` 之后。
  - **`dsh-tool-ask-user`** — 在根 `ToolRuntime` 上注册面向模型的 `ask_user_question` 工具，每个 Edge agent 都能提出结构化问题。Edge 系统提示要求模型在需要决策或缺少信息时使用它。
  - **`dsh-api-remotes`**（宿主入口）— 拥有转发事件的选择集（`api-session/*`、`user-questions/request`、`commands/change`、`settings/document-updated` 等），经网关的待处理事件记账送达浏览器 `$events` 流。它取代了 Edge 手写的只发不收 `$events` 事件源（净减 47 行）。断线重连后待处理问题由网关自行重新投递。
  - **`dsh-scope`** — 两者的 peer 依赖，显式钉死。

自 0.28.0 起（[#341](https://github.com/pawaca/dsh-edge/pull/341)，关闭 [#339](https://github.com/pawaca/dsh-edge/issues/339)），`userQuestions` 的 Typert 反射也已注册，Web 卡片的 `attachWait` 和 `userQuestions/answer` 因此能到达宿主：限时问题在倒计时让 agent 继续之后再作答，不再失败。`userQuestions/answer` 会先恢复冷会话，与其他 agent 作用域的调用一样。同一改动还注册了上游的 `remoteAccess` 反射，Web shell 跟随其 `remoteAccess/follow` 流。

### Edge 自有接缝
上游宿主运行 Node web server，其 `ctx.connection.rpc.intercept('/api', claims, dispatch)` 把网关声明的每个 Remote RPC（包括 `$events/result`）交给一条分发路径。Workers 没有这样的服务器，所以 `EdgeTypertConnection`（`edge-typert-connection.ts`，约 130 行）提供一个最小的 `ctx.connection`，捕获网关注册的拦截器以及上游插件注册的 HTTP 路由，后者自 0.28.0 起由 Durable Object 分发（见 [HTTP 服务器](HTTP-Server-zh)）。`instance.ts` 把 `POST /api/$events/<method>` 经该拦截器分发，而不是 Remote 的 `invoke()` 路径（后者此前对 `$events/result` 返回 404，浏览器永远无法结算 waterfall）。Edge 代码中不含任何协议逻辑。

### 线路契约（全部上游）
  - `$events` 流打开 → `{ type: 'ready', clientId, host: { home } }`
  - 问题 → `{ type: 'waterfall', event: 'user-questions/request', eventId, agentId, request: { questions } }`
  - 取消 → `{ type: 'cancel', eventId }`
  - 回答 → `POST /api/$events/result`，载荷 `{ rpcId, payload: { args: { clientId, eventId, outcome } } }` → `{ type: 'server-response', rpcId, result: { ok, … } }`

该路由与其他 `/api/*` 路径一样位于 owner 鉴权之后。

### 客户端
`dsh-client-ui-user-questions` 本就在已审核的启动图中；它把问题渲染为接管 composer 的卡片，关闭卡片不作答会向调用者返回 `ASK_CANCELLED`。

### 尚存限制
  - Edge API 中遗留的 `respond` 处理器与此路径无关，仍返回 `not-pending`；浏览器只通过 `$events/result` 结算问题。
  - 工具审批（0.16.0）使用独立的上游 `dsh-user-approval` 服务及其自有 composer UI，而非 `ctx.userQuestions`；见 [审批](Approval-zh)。权限预设未安装。

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| `UserQuestionService`（`dsh-user-questions`） | 复用 | ✅ 已安装 |
| `ask_user_question` 工具（`dsh-tool-ask-user`） | 复用 | ✅ 已安装 |
| 转发事件（`dsh-api-remotes`） | 复用 | ✅ 取代 Edge 事件源 |
| `EdgeTypertConnection` + `/api/$events/result` 路由 | 桥接 | ✅ Edge 自有传输接缝 |
| 客户端问题 UI | 复用 | ✅ 已在客户端包中 |

## 历史

0.11.0 之前本页假定需要编写一个 WebSocket `UserQuestionProvider`。上游并没有 provider 接口；该接缝是网关本就会转发的 waterfall，Edge 只需要连接接缝和 `$events/result` 路由。
