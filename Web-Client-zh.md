# Web Client 架构
上游浏览器侧 Cordis 应用组装与客户端-服务端数据通路在 Edge 中的适配。

上游参考：[Web Client Architecture](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-client)

## 上游提供了什么

Web Client 是一个 6 层浏览器侧 Cordis 应用，由独立加载的插件组装而成：

  - **Host 应用** — 拥有权威状态、持久化、mutation 顺序、访问策略和 stream 生产。
  - **传输与 API assembly** — 建立 Client generation，公开生成的 `ctx.remote.<namespace>` method 和 stream，转发选定的 Cordis event，承载取消和结果。
  - **Client model** — 维护不依赖 React 的 Host 状态镜像（`ClientSessions` → `SessionManager` → `Session`；`ClientWorkspaceModel`），处理 stream/unary 竞态合并，拥有对象 identity 和订阅。
  - **UI adapter** — 将 model observable 转换为 root 或 Session scope 的标准 Slot source，不接管业务状态所有权。
  - **Conversation 数据** — 将标准 event 与 packed Assistant 历史批次组装成独立的 target snapshot（`chat`、`trajectory` 或其他已注册 target）。
  - **组合与渲染** — 声明扩展位置、推导组件 props、将 observable 绑定为 React hook，挂载最终组件树。

Remote 通信使用 Typert Remote 装饰器，生成严格的 descriptor、运行时 codec、declaration merge 和 source map。客户端侧 `api-remotes` assembly 将具体方法挂载到 `ctx.remote.<namespace>`。

重连分为物理恢复与逻辑恢复：Gateway mux 恢复物理 WebSocket；Connection 发布新 generation 后，每个 `RemoteStream` 独立重开自己的逻辑源。持久 Session journal 校验逻辑 seq range 并根据每个 generation 的 opening snapshot 替换窗口；Session control 与 Workspace stream 保留最后发布的值，再用新 baseline 原子替换。

## Edge 改了什么

### 复用：完整的上游 Web Client
Edge 不自行编写 Web Client。独立组装脚本（`standalone/scripts/assemble-standalone-web.mjs`）生成 `dist/index.html`，通过 `window.__DSH_BOOT__` boot graph 加载 **52 个上游预构建插件**和 Edge 插件（0.19.0 的 `standalone/expected-boot-graph.json` 共 53 条），包括 `dsh-client-modules`、`dsh-client-connection`、`dsh-client-ui-renderer`、`dsh-client-ui-conversation`、`dsh-api-gateway`/`dsh-api-remotes`、右侧边栏等。所有插件均来自 `@deepseek-ai/*` 上游包，位于 `dist/plugins/`。

### 复用：经过审阅的插件清单（0.19.0，[#244](https://github.com/pawaca/dsh-edge/pull/244)）
插件清单跟随上游 0.2.0 的 Web 组合，但排除了 Edge 不提供宿主端的客户端插件，否则它们只会显示错误：

  - 产品统计（`dsh-client-product-analytics`）；
  - PTY 终端（`dsh-api-terminal-controller`、`dsh-client-ui-sidebar-terminal`；见 [PTY 会话](PTY-Session-zh)）；
  - DeepSeek 账号登录（`dsh-client-ui-settings-account`；Edge 使用 API key 认证）；
  - 插件管理器（`dsh-client-ui-plugin-manager`）及挂在其中的 shell 和子代理设置页。自 0.22.0 起提供 agent loop 和 web 搜索两个设置页：Edge 在“设置 → 内置插件”中承载它们的卡片，并提供它们的设置命名空间（见[插件清单](Plugin-Inventory-zh)）；
  - 会话日志上传偏好（`dsh-client-ui-settings-session-log`）和权限预设选择器（`dsh-client-ui-permission-presets`）；
  - “更多”菜单项（`dsh-client-ui-entry-customization`，0.33.0，[#394](https://github.com/pawaca/dsh-edge/pull/394)）：其中的“浏览其他插件”和“创建你的插件”需要插件页面和 Creator 预设。改由 Edge 插件填充会话标题栏的“更多”菜单（见下文）；左侧栏和引导页的“更多”菜单不显示。

上游通过 Loader 加载每个浏览器插件宿主端的 `Config`，并以该插件在 Web 组合中的条目 id 作为设置命名空间提供。Edge 没有 Loader，因此为随附的客户端以相同 id 注册相同的 schema（主题、语言、对话视图、忙碌时发送行为、预览提示、开发者工具）；某个随附的客户端插件新增实时设置而未登记时，会有测试失败。Edge 唯一的基础值覆盖是让对话中的链接仍在浏览器新标签页打开，和 0.19 之前一样（改一项设置即可使用应用内浏览器）。设置控制器报告没有本地设置文件，因此页面不提供"打开配置文件"操作。

### 桥接：WebSocket 传输
Edge 的 Durable Object 实现两个下行通道和一个 Remote 流通道：

  - `mux` 通道（`/api/events.mux`）— 会话事件、投影变更、队列更新的多路复用推送。
  - `host` 通道（`/api/events.host`）— 会话生命周期、工作区变更、agent 错误。
  - `remote.mux` 通道（`/api/remote.mux`）— 客户端的 Remote 流（例如 `session/control` 和 `workspaceFiles/changes`），经上游网关打开。0.19.0 起上游帧原样透传（见 [HTTP 服务器](HTTP-Server-zh)）。

使用 Cloudflare Hibernatable WebSockets API（`this.ctx.acceptWebSocket()`）。`mux` 连接时发送完整 baseline（所有现有会话及其队列）。两个事件通道仅下行——客户端消息被拒绝。

### 桥接：HTTP API
Typert Remote 调用经 `handleTypertRpc()` 交给上游网关。`edge-api.ts` 实现原 `ApiProxy` 的操作（`sessions.*`、`workspace.*`、`skills.*`、`settings.*`、`credentials.*`、`llm.*`、`agentPresets.*`）；它保留 Edge 自有的 session 生命周期，并响应没有已挂载控制器提供的 Remote 调用。见 [HTTP 服务器](HTTP-Server-zh)。

### 新增：Edge 浏览器插件
`packages/client/ui-edge` 是 Edge 唯一自编的浏览器代码，通过 Slot 系统注入：

  - `EdgeSettingsSection`（Settings → DSH Edge）— 部署信息、发布渠道与版本检查、实例能力、Linux 容器卡片、工具权限、退出登录。
  - `EdgeMcpSection`（Settings → MCP Connectors）— Edge 的 MCP 服务器管理（见 [MCP 客户端](MCP-Client-zh)）。
  - `EdgeViewsMenu`（0.33.0，[#394](https://github.com/pawaca/dsh-edge/pull/394)）— 注册到 `conversation.session.header.views.actions`，列出窄屏上被收出标签行的会话视图，选中即切换。所有视图都放得下时，菜单只显示一行不可点击的提示。不注册的话标题栏没有“更多”按钮，被折叠的视图就打不开。自 0.34.0 起（上游 rc.4，[#397](https://github.com/pawaca/dsh-edge/pull/397)），“更多”按钮名称保持不变，菜单用 `aria-current` 标出当前视图；视图标签只在名称显示不全时显示完整名称提示。
  - 对话文件链接的下载回退：包装生成的 `ctx.remote.session.openWorkspacePath`，宿主拒绝原生打开时经 `/api/workspace/file` 以浏览器下载方式提供文件（0.11.0，[#143](https://github.com/pawaca/dsh-edge/pull/143)）。

原先的 `EdgeDirectoryFlow` 弹窗已在 0.11.0 移除；工作区创建改用上游 `dsh-client-ui-directory-picker-browse` 对话框（见[工作区](Workspace-zh)）。

## Edge 没有改什么

  - 浏览器模块加载器（`__ModuleLoader__` facade、`__DSH_BOOT__` graph）
  - Client model 架构（`ClientSessions`、`SessionManager`、`Session` 层级）
  - Workspace model（`ClientWorkspaceModel` baseline/increment 合并）
  - Remote 通信生成机制（`ctx.remote.*`、API Gateway dispatch）
  - Conversation 数据组装（target snapshot、packed run 处理）
  - UI adapter / Slot / React 渲染管线
  - 重连语义（持久 journal seq 校验、control/workspace baseline 替换）
  - 包边界规则（跨包仅 `import type`、Cordis service injection）

## 数据通路

| 路径 | 顺序 |
|---|---|
| 持久会话展示 | Host session log → packed Remote `follow`/`page` → Client `SessionEventLikeEntry` 窗口 → Conversation Context → target snapshot → Slot view → React |
| 瞬态控制 | Host control baseline → Remote snapshot stream → `SessionManager` queue/job/projection → Session + list snapshot → hooks → component |
| 工作区状态 | Host baseline + increment → `ClientWorkspaceModel` → `ctx.workspaces.list` → `useWorkspaces` → sidebar / hero / navigation |
| 用户命令 | component callback → inject face 或 Slot owner → `ctx.sessions` / `ctx.workspaces` / 生成的 Remote → Host Controller → 权威 update → stream/event 回到 Client |

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| 52 个上游 client 插件 | 复用 | `dist/plugins/` 中的预构建 bundle |
| 客户端设置命名空间 | 桥接 | `edge-client-settings.ts` 注册宿主端 `Config` schema |
| 模块加载器 / boot graph | 复用 | `dist/index.html` 内联脚本 |
| WebSocket mux + host 通道 | 桥接 | `instance.ts` `openDownlink()` / `broadcast()` |
| HTTP Edge API | 桥接 | `edge-api.ts`（原 `ApiProxy` 操作） |
| Edge 设置、MCP 连接器、折叠视图菜单、文件下载回退 | 新增 | `packages/client/ui-edge` |

> **关键观察**：Edge 对 Web Client 的策略是 100% 复用上游浏览器应用。Edge 仅在服务端提供符合上游协议的传输层（WebSocket + HTTP），加上一个通过 Slot 注入的极小 Edge 专属 UI 插件。浏览器侧没有任何 fork、monkey-patch 或自定义渲染器。

## TODO

> **每次升级上游基线时审阅插件清单。** 组装脚本读取上游的 Web 组合，因此新的 client 插件随基线升级进入；在每个新条目被使用或归类之前，`pnpm run upstream-parity` 会失败，`standalone/expected-boot-graph.json` 记录审阅过的 boot graph。Edge 不提供宿主端的新 client 插件应加入 `assemble-standalone-web.mjs` 的排除列表，有实时设置的插件需要在 `edge-client-settings.ts` 中登记。
