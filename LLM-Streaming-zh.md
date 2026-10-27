# LLM 流式传输
上游模型流式传输和提供者抽象层在 Edge 中的适配。

上游参考：[LLM Streaming](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/llm-streaming)

## 上游提供了什么

LLM 子系统（`ctx.llm`）提供完整的模型交互栈：

- **LlmRuntime** — 提供者注册、模型目录、调用准备、重试策略和分发每个请求的 `llm/stream` 瀑布。
- **Adapter 契约** — 每个提供者实现 `stream()`，发出封闭联合的 `StreamChunk` 类型（text-delta、reasoning-delta、tool-call-delta、usage、finish）。严格排序：usage 在 finish 之前，终止后无 chunk。
- **BlockAssembler** — 增量式将原始 chunk 组装为完整的 `ContentBlock` 和冻结的 assistant `Message`。
- **模型选择** — 三级解析：session 日志 → 部署默认 → 适配器默认。目录是建议性的——适配器接受未列出的模型 id。
- **Token 计量** — 不重叠计数：input、output、cache-read、cache-write、reasoning（仅信息性）。

## Edge 改了什么

### LlmRuntime
`LlmRuntime` 原封安装。流式协议、块组装、重试策略解析、模型发现和 `llm/stream` 瀑布完全是上游代码。

自上游 0.2.0 起，一次适配器调用就是一次提供者请求：失败请求的重试由 `@deepseek-ai/dsh-llm-retry` 负责，它在持久的步骤边界响应 `agent/request-error`。Edge 自 0.20.0 起原样挂载它（[#262](https://github.com/pawaca/dsh-edge/pull/262)）。采用 DeepSeek 提供者默认的 normal 模式策略：遇到限流、服务端错误、超时、网络错误或空响应时，在同一轮内最多重试 5 次，等待 0.5–10 秒，或按服务端 `Retry-After` 要求的时长；每次重试都在等待之前记入日志（`llm/retry`、`llm/retry-started`）。重试无法解决的错误不会重试，例如模型不存在（404）。

### DeepSeek 适配器
0.19.0 起（[#244](https://github.com/pawaca/dsh-edge/pull/244)），Edge 挂载上游 `@deepseek-ai/dsh-llm-deepseek-api-key` 插件；上游 0.2.0 把 `dsh-llm-deepseek` 拆成 API key 和账号两个版本，Edge 不提供账号登录。该插件注册 `deepseek-official` 提供者，只使用 DeepSeek 的 Anthropic 兼容 Messages API（`<baseURL>/v1/messages`），处理上下文窗口溢出映射，并提供模型目录和推理强度元数据。适配器本身未修改；Edge 只加了三处很薄的代码（`src/edge-llm-settings.ts`、`src/fetch-redirect-error.ts`）：

  - **实时设置。** 上游 0.2.0 的提供者从插件 Loader 条目获取实时配置。Edge 没有 Loader，因此自行以上游条目 id `llm-deepseek` 注册提供者的设置命名空间（部署配置作为基础值），把提供者的 fiber 命名为该条目以便 Models 页面找到它，并把每次保存的修改提交到运行中的提供者。0.18 上在 Models 页面做的修改保存在 `llm-deepseek` 下，继续生效。
  - **旧端点映射**（0.19.0，[#246](https://github.com/pawaca/dsh-edge/pull/246)）。0.18 使用的 DeepSeek OpenAI 兼容根地址在 Messages 协议下返回 404。`https://api.deepseek.com`、`/v1`、`/beta` 会映射到 `https://api.deepseek.com/anthropic`，`DEEPSEEK_BASE_URL` 和 Models 页面保存的 Base URL 都适用（后者在启动时改写一次，页面显示的就是实际使用的值）。其他端点（例如网关）保持不变；如果返回 404，这一轮的错误会附上提示：该端点可能不支持 Messages API，以及在哪里修改（Models 页面或 `DEEPSEEK_BASE_URL`）。提示不会复述端点地址，因为地址里可能带有凭据。
  - **`redirect: 'error'`。** Workers 的 `fetch()` 不支持这种模式，而上游提供者用它拒绝重定向。Worker 入口最先导入的一个垫片按 Fetch 标准实现它：请求时不跟随重定向，收到重定向时以网络错误失败。

### 其他服务商（0.26.0，[#300](https://github.com/pawaca/dsh-edge/pull/300)）

Edge 以上游 Loader 条目 id `llm-pi-ai`（即 Models 页面编辑的命名空间）挂载上游 `@deepseek-ai/dsh-llm-pi-ai`，并注册 `@deepseek-ai/dsh-llm/typert`，让页面调用的 `llm.listConfigurableProviders`、`llm.listProviders` 和 `llm.discoverModels` 由上游 `LlmRuntime` 处理。路由可以在任意 HTTP(S) Base URL 上使用 OpenAI chat completions、OpenAI responses 或 Anthropic messages 协议；key 由 credentials 服务（DO KV）按路由的 `apiKeyEnv` 保存。默认没有任何路由。

  - **与 Loader 对齐。** `commitVolatile` 在只改可变值的保存之后会发出 `loader/volatile-update`，只投递给插件实际运行的 fiber（`fiber.ctx.fiber`，而不是 `ctx.plugin()` 返回的句柄），并在保存时执行服务商自己的 `internal/config` 检查。没有这个通知时，pi-ai 不会注册保存的路由，DeepSeek 保存的重试策略也到不了正在运行的路由。设置值是冻结的，所以服务商字典从副本解析。
  - **凭据边界。** 设置文档是明文，所以路由的 Base URL 不能带账号密码、查询参数或片段；请求头采用白名单（`HTTP-Referer`、`Referer`、`X-Title`、`OpenAI-Organization`、`OpenAI-Project`、`anthropic-beta`）；每个路由必须有自己的 key 名，且不能是 `DEEPSEEK_*`、`MCP_TOKEN_*`、`DSH_EDGE_*`（没有 key 名时 pi-ai 会读 `process.env`，而 Workers 会把部署的 secret 放在那里）；已被其他适配器占用的路由 id 会被拒绝。
  - **不提供。** 依赖本地登录或本地凭据文件认证的服务商（GitHub Copilot、OpenAI Codex，以及使用本地凭据的 Bedrock 或 Vertex）。会话标题仍由 DeepSeek 生成。

### 通过 Worker 环境变量配置
Edge 通过 Worker 环境变量配置适配器，替代上游的 CLI 参数或配置文件：

| 环境变量 | 默认值 | 用途|
|---|---|---|
| `DEEPSEEK_API_KEY` | — | 提供者认证（BYOK）|
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com/anthropic` | Messages API 端点（自定义部署）。DeepSeek 的旧根地址会映射到默认值（0.19.0）|
| `DEEPSEEK_MODEL` | `deepseek-flash` | 部署默认模型，在所有者首次选择模型前用于新 session（0.18.0，[#240](https://github.com/pawaca/dsh-edge/pull/240)；0.19.0 起为 DeepSeek-V4.1-Flash）|
| `DEEPSEEK_MAX_OUTPUT_TOKENS` | `256000` | 每请求输出 token 上限|
| `DEEPSEEK_REASONING_EFFORT` | `high` | 思考深度（off/low/high/max）|
| `DEEPSEEK_STREAM_IDLE_TIMEOUT_MS` | `120000` | 流无数据时的最大等待|

所有变量在 DO 初始化时验证（`deepseek.ts`）。无效值立即抛错——无静默降级。

### 模型目录
0.19.0 起上游模型目录为 DeepSeek-V4.1-Flash（`deepseek-flash`，支持图片）和 V4 Pro（`deepseek-v4-pro`）；上游去掉了 V4 Flash 和视觉预览版。已有 session 继续使用其记录的模型，DeepSeek API 仍然接受 0.18 的模型 id。0.18 上在 Models 页面做的修改会保存整份模型列表，因此这类实例可能仍列出 0.18 的模型 id。

自 0.33.0 起（[#394](https://github.com/pawaca/dsh-edge/pull/394)，上游 rc.3），当模型列表为内置目录且 Base URL 为官方地址时，provider 从 DeepSeek 官方 `GET /models` 获取模型列表；自定义列表或其他地址不发请求。Durable Object 启动后的第一次模型请求最多等待 5 秒（`modelsTimeoutMs`），超过 10 分钟（`modelsMaxAgeMs`）的列表在后台刷新，获取失败时保留上一次成功的列表或使用内置目录。两个设置都显示在 Models 页面。内置目录的上下文窗口为 1,048,576 个 token（原为 1,000,000）。

### 模型选择持久化
`EdgeModelSelectionBridge` 将每 session 的模型选择持久化到 DO KV（`dsh-edge:session-model:{id}`）。上游存在本地文件系统。该桥提供内存缓存 + 异步 KV 降级，匹配上游的三级解析：session 日志 → 保存的选择 → 默认值。

默认值来自上游的 `agentDefaultModel` 接缝，Edge 以 `EdgeAgentDefaultModel` 实现，存放在 DO KV（`dsh-edge:agent-default-model`）。与上游一致，任一 session 中最近选择的模型成为新 session 的起始模型；`DEEPSEEK_MODEL` 只是所有者首次选择前的初始值。新默认值只在 KV 写入成功后才生效，因此保存失败时保留原默认值（0.18.0，#240）。见[用户设置](User-Settings-zh)。

### 文件上传索引
`DurableObjectUploadIndex` + `DeepSeekFileStore` 追踪上传到 DeepSeek API 的图片附件。上游用本地文件系统索引；Edge 用 DO KV（`dsh-edge:file-upload-index`）。

### 附件存储分层
Edge 支持两种图片存储后端。首次使用的后端按所有者实例固定（`dsh_edge_attachment_state`），因此认领或升级不会使已有的图片引用失效：

| 实例 | 后端 | 存储 | 限制|
|---|---|---|---|
| 新安装，以及无图片功能时期的部署 | `temporary-do` | DO SQL 表，512 KiB 分块 | 每实例 64 MiB|
| 已固定使用 R2 的现有实例 | `private-r2` | 私有 Cloudflare R2 存储桶 | Edge 不设总量上限|

自 0.18.0（#229、#231）起，安装器将新安装的图片存储在 Durable Object 中，不再询问 R2；更新会保留已标记或已绑定的后端，因此 R2 实例继续使用 R2。如果已固定的 R2 binding 缺失，附件存储会报错，而不是切换后端。

两种后端在上传时接受相同的图片格式和大小（PNG/JPEG；每条消息 4 张；每张 3.5 MiB；合计 7 MiB）。差异在于持久性和容量——DO 存储绑定于 Durable Object 的生命周期，R2 提供独立的对象存储。

## Edge 没有改什么

- 流式协议（StreamChunk 联合、排序不变量）
- Adapter 契约（10 条不变量、单次尝试）
- 块组装和消息冻结
- 重试策略解析（默认：5 次重试、指数退避）。由 `dsh-llm-retry` 执行，0.20.0 起已挂载
- Token 计量和计费计算
- 模型目录和推理强度解析
- `llm/stream` 瀑布拦截

## 性能特征

### 流式延迟
流式路径：浏览器 → Worker → DO → DeepSeek API → SSE chunk 原路返回。Edge 比上游多一跳（Worker → DO），但在 Cloudflare 内部网络中（亚毫秒）。主导延迟是 DeepSeek API 的首 token 时间（通常 500ms–2s，取决于模型和推理强度）。

### 空闲超时
流空闲超时（`DEEPSEEK_STREAM_IDLE_TIMEOUT_MS`，默认 120s）在窗口内无 chunk 时中止请求。防御挂起的 API 连接。值上限为 `MAX_TIMER_DELAY_MS`（2,147,483,647ms）——V8 定时器限制。

### BYOK 模式
Edge 使用自带密钥模式——用户通过 `DEEPSEEK_API_KEY` 环境变量或凭据 UI 提供 DeepSeek API 密钥。Edge 侧无 token 计量或计费。API 费用由用户直接与 DeepSeek 结算。

## 架构总结

| 组件 | 分类 | Edge 代码|
|---|---|---|
| LlmRuntime |  | 一行 `ctx.plugin()` 调用|
| DeepSeek 适配器 |  | `edge-llm-settings.ts`：挂载、实时设置、404 提示|
| `redirect: 'error'` 垫片 |  | `fetch-redirect-error.ts`（约 20 行）|
| 环境变量配置 |  | `deepseek.ts`（约 100 行，含旧端点映射）|
| 模型选择桥 |  | `model-selection-bridge.ts`（约 90 行）|
| 上传索引 |  | `do-upload-index.ts`（约 90 行）|

>
**关键观察**：LLM 子系统是最关键的上游能力，需要零业务逻辑适配。所有 Edge 代码都是配置映射（环境变量和 `llm-deepseek` 设置命名空间 → 插件配置）、存储委托（文件系统 → DO KV）和一个 Fetch 标准垫片。流式协议、适配器和组装 100% 上游；请求重试由上游 `dsh-llm-retry` 负责（0.20.0）。
