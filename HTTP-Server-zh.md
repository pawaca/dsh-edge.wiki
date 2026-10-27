# HTTP 服务器
Edge 用 Cloudflare Workers 的 `fetch()` 替换了上游的 Node.js HTTP 服务器。

> 上游参考：[HTTP 服务器](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-server)

## 上游提供了什么
`dsh-host-webserver` 是一个 Node.js HTTP 插件，提供 `ctx.webServer`，支持命名路由注册、index.html 变换和 fallback 处理器。它不属于 agent loop——纯粹的浏览器 HTTP 投递。其他插件注册功能路由，包括 `/api` 桥接和 HMR 流。

路由匹配顺序固定：精确表优先，然后最长前缀匹配，最后 fallback。`/api` 调用是 Typert Gateway 的 `@Remote` 方法。上游 0.2.0 移除了独立的 API Proxy：其一元操作移到了各自所属的 Remote 服务上（例如 `llm.models` 改为 `session/modelCatalog`，`settings.*` 改为 `settings/*`）。

## Edge 改了什么

### **替换件** Workers fetch() 替换 Node.js HTTP
`DshEdgeInstance.fetch()` 替换了上游的 `ctx.webServer`。请求依次经过以下分发点，首个匹配即短路：

| # | 处理器 | 协议 | URL 示例 | 状态 |
|---|---|---|---|---|
| 1 | `connectionRoute()` | 上游 HTTP 路由 | `/api/file`、`/api/session/uploadFileBinary` | ✅ 上游注册（0.28.0） |
| 2 | `handleTypertRpc()` | A: Typert | `/api/goals/edit`、`/api/commands/list` | ✅ 自动路由 |
| 3 | `$events` 拦截器 | A: Typert | `/api/$events/result` | ✅ 网关自有端点（0.11.0） |
| 4 | `openDownlink()` / `openRemoteMux()` | WebSocket | `/api/events.mux`、`/api/events.host`、`/api/remote.mux` | ✅ |
| 5 | Edge REST 资源 | C: Edge REST | `/api/skills`、`/api/approval-mode`、`/api/runtime`、`/api/mcp-servers` | ✅ Edge 自有 |
| 6 | `apiFetch()` | B: Edge API | `/api/session.prompt` | ⚠️ 重实现 |
| 7 | `parseSessionRoute()` | C: Edge REST | `/api/sessions/:id/prompt` | ✅ Edge 自有 |
| 8 | Assets fallback（Worker 入口） | 静态 | `/index.html` | ✅ |

自 0.28.0 起（[#355](https://github.com/pawaca/dsh-edge/pull/355)），上游插件通过 `connection.fetch.register` 注册的路由最先分发，赶在 Typert RPC 解析认领两段式路径之前。其中两个在上游处理器外加了 Edge 处理；`/api/session.export` 仍由 Edge 导出器处理（见[会话持久化](Session-Persistence-zh)）：

  - **`GET /api/file`**（`SessionMediaReferences`）：所有检查由上游的 `HEAD` 完成，之后正文从 VFS 流式返回（见[工作区文件 API](Workspace-Files-API-zh)）。
  - **`POST /api/session/uploadFileBinary`**（`dsh-client-file-upload`）：Worker 在转发任何字节之前要求声明 `content-length`（未声明返回 411，超过 64 MiB 返回 413）；Durable Object 先恢复冷会话，并在应答前读完未读的请求体（见[附件](Attachment-zh)）。

在 `handleTypertRpc()` 内部，`session/{list,create,prompt,cancel,updateQueue,selectModel,rename,fork}` 仍由 Edge 实现处理，因为 Edge 掌握轮次生命周期（agent 按轮次打开，轮次结束即释放）。其他斜线格式调用都交给上游网关；只有当结果表明没有已注册的控制器提供该端点时（例如 0.2.0 的 `gateway/invocation-unavailable`），才回退到 Edge API。校验和业务错误按网关报告的原样返回。自 0.30.0 起（[#377](https://github.com/pawaca/dsh-edge/pull/377)），Edge 的 `rename` 通过上游的 `sessionTitle.rename` 完成，`fork` 遵循上游的会话控制器（见[会话标题](Session-Title-zh)和[会话](Session-zh)）。

自 0.28.0 起（[#357](https://github.com/pawaca/dsh-edge/pull/357)，关闭 [#344](https://github.com/pawaca/dsh-edge/issues/344)），Edge 自己处理的方法（上述 session 调用，以及 workspace、settings、agent preset 和凭据的回退处理）也以上游的错误码和详情应答：`session/*`（例如 `session/not-found`、`session/model-unavailable`、`session/attachment-invalid`）、`workspace/*`、`settings/*`、`agent-preset/*`、`gateway/*`，以及带 `ref` 的 `credential/rejected`。因此 Web 应用会为每种失败显示它自己的本地化消息。队列已满时返回 `session/agent-busy`。

**迟到的停止。** 带守卫（`x-dsh-edge-turn-seq`）的取消如果在其轮次结束后才到达，对已存在的会话会被接受（与上游的取消一致），否则返回 `session/not-found`。在 Typert 路由上，它到达取消处理器之间没有 await，因此不会误停一个刚开始的新轮次；旧的 `/api/session.cancel` 路由自行应答，不取消任何东西。

### 为什么有三种协议

**A: Typert Remote**（斜线格式：`goals/edit`）— cordis Service 的 `@Remote` 方法，由 `TypertGatewayService` 自动发现。客户端调用 `ctx.remote.goals.edit()`。完全上游——Edge 只做 HTTP 到 gateway 的路由。

**B: Edge API**（点号格式：`session.prompt`）— 协调多个 Service 的编排操作。上游曾通过 `ApiProxyService` 提供这些操作；它在 0.1.2-rc.1 移除了 `dsh-host-apiproxy`，从未发布 `dsh-apiproxy`，并在 0.2.0 把剩余的一元操作移到了各自所属的 Remote 服务上。Edge 手写了 `createEdgeApi()`（`src/edge-api.ts`，约 1,250 行）作为简化替代。它处理点号格式调用，也响应上文所述的斜线格式调用（Edge 自有的 session 生命周期，以及没有已挂载控制器提供的端点）。这是 Edge 中最大的上游重实现。

自 0.11.0 起，网关自有的 `$events/<method>` 端点（浏览器对转发用户提问的回答）经上游网关在 Edge `connection` 接缝（`EdgeTypertConnection`）上注册的 RPC 拦截器分发，而不是经 Remote 的 `invoke()`（后者对它们返回 404）。对话中的文件链接经 `GET /api/workspace/file` 下载（[#143](https://github.com/pawaca/dsh-edge/pull/143)）；宿主通过 `SessionControllerInternals` 接缝组合 `SessionController`，使 `session/openWorkspacePath` 报告原生打开在 Workers 上不可用，`session/canOpenWorkspacePath` 为 false。0.19.0 起（[#244](https://github.com/pawaca/dsh-edge/pull/244)），上游新增的 reveal 和 open-with 钩子同样被拒绝，也不列出任何桌面应用。

**C: Edge REST**（路径参数：`/sessions/:id/...`）— 上游通过进程内 apiproxy 调用完成的 session 生命周期操作。Edge 需要单独的 HTTP 端点，因为这些操作跨 Worker → DO 边界。不是新业务逻辑——是两个 Cloudflare 运行时之间的传输桥。

### **替换件** DO 休眠 API 替换 Node.js WebSocket
Edge 用 DO 休眠 API（`WebSocketPair`、`ctx.acceptWebSocket()`、`ctx.getWebSockets(channel)`）替换 Node.js HTTP upgrade。Socket 按 `'mux'` / `'host'` / `'remote.mux'` 标记，可跨 DO 休眠存活。

### **桥接** 上游 0.2.0 的传输协议（0.19.0，[#244](https://github.com/pawaca/dsh-edge/pull/244)）
  - **结果封装。** Typert 结果按上游 `Connection` 的方式封装：JSON 信封，或带 `metadata` 信封、每个字节值一个分段的 `multipart/form-data`（例如 `workspaceFiles/readBytes`）。
  - **流。** `/api/remote.mux` 上的 Remote 流按 0.2.0 网关流接口的要求，以空上行和进程内 operator 对端打开；没有已挂载的端点声明客户端到宿主的数据项。
  - **会话控制。** 0.2.0 的 `session/control` 流原样透传：客户端只接受投影基线和带序号的投影帧，Edge 之前注入的队列帧会在第一轮之后让该流中断。Edge 在准入前暂存的输入，现在作为发送它的标签页自己的回显显示。

## Edge 没有改什么

  - 路由优先级（Typert 优先）、信封格式、双通道推送
  - 客户端连接逻辑（52 个上游客户端插件不变）

## 性能特征
**分发**：少量检查（正则、字符串、前缀）。亚毫秒，实际耗时取决于 handler。

**WebSocket 广播**：O(已连接客户端)，通常 1–3 个标签。DO 休眠保持 socket 存活无需 isolate 开销。

## 架构总结
| 组件 | 分类 | 上游对应 |
|---|---|---|
| Workers `fetch()` | **替换** | `ctx.webServer` |
| DO 休眠 WebSocket | **替换** | Node.js HTTP upgrade |
| Typert 路由 | **桥接** | `Connection.rpc.intercept` |
| `EdgeTypertConnection`（`$events/result`） | **桥接** | Node web server 提供的 `ctx.connection` |
| Connection 路由（`connection.fetch.register`） | **桥接** | 上游插件挂在 Node web server 上的路由（0.28.0） |
| `createEdgeApi()` | ⚠️ 重实现 | `ApiProxyService`（上游已移除；0.2.0 起一元操作为 Remote） |
| 结果封装、流对端 | **桥接** | 上游 `Connection` 传输协议（0.19.0） |

> **关键观察**：HTTP 服务器是被最彻底替换的上游组件。功能契约保留——相同的路由优先级、信封格式、双通道 WebSocket。客户端无法分辨服务端是 Node.js 还是 Workers。主要设计债是 `createEdgeApi()`：约 1,250 行重实现的 handler。上游已没有可采用的 API Proxy，方向是通过上游各自的 Remote 所有者提供每个操作，并退役对应的 Edge handler。

## TODO
> **已在 0.9.0 完成**：`CommandRuntime` 落地后 `handleEdgeRemote` 桩已删除（[#95](https://github.com/pawaca/dsh-edge/issues/95)、[#122](https://github.com/pawaca/dsh-edge/pull/122)）。

> **TODO**: **用上游 Remote 所有者逐步退役 `createEdgeApi()` 的 handler**（[#96](https://github.com/pawaca/dsh-edge/issues/96)）。上游 0.2.0 已没有 API Proxy：`dsh-apiproxy` 从未发布（npm 上仍不存在），其一元操作现在位于各自所属的 Remote 服务上。Edge 已经只在没有已挂载控制器提供某端点时才回退到自己的 handler；剩下的工作是让按轮次的 agent 生命周期与上游 `SessionController` 协调，使 `session/*` 生命周期调用也能交给上游。
