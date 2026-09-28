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
`LlmRuntime` 原封安装。流式协议、块组装、重试策略、模型发现和 `llm/stream` 瀑布完全是上游代码。

### DeepSeek 适配器
上游 `dsh-llm-deepseek` 适配器原封安装。注册 `deepseek-official` 提供者，基于 DeepSeek API 实现流式契约，处理上下文窗口溢出映射，提供模型目录和推理强度元数据。无 Edge 专属适配器代码。

### 通过 Worker 环境变量配置
Edge 通过 Worker 环境变量配置适配器，替代上游的 CLI 参数或配置文件：

| 环境变量 | 默认值 | 用途|
|---|---|---|
| `DEEPSEEK_API_KEY` | — | 提供者认证（BYOK）|
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | API 端点（自定义部署）|
| `DEEPSEEK_MODEL` | `deepseek-v4-flash` | 部署默认模型，在所有者首次选择模型前用于新 session（0.18.0，#240）|
| `DEEPSEEK_MAX_OUTPUT_TOKENS` | `256000` | 每请求输出 token 上限|
| `DEEPSEEK_REASONING_EFFORT` | `high` | 思考深度（off/low/high/max）|
| `DEEPSEEK_STREAM_IDLE_TIMEOUT_MS` | `120000` | 流无数据时的最大等待|

所有变量在 DO 初始化时验证（`deepseek.ts`）。无效值立即抛错——无静默降级。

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
- 重试策略（默认：5 次重试、指数退避）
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
| DeepSeek 适配器 |  | 一行 `ctx.plugin()` 调用 + 配置|
| 环境变量配置 |  | `deepseek.ts`（约 80 行）|
| 模型选择桥 |  | `model-selection-bridge.ts`（约 60 行）|
| 上传索引 |  | `do-upload-index.ts`（约 40 行）|

>
**关键观察**：LLM 子系统是最关键的上游能力，需要零业务逻辑适配。所有 Edge 代码都是配置映射（环境变量 → 插件配置）和存储委托（文件系统 → DO KV）。流式协议、适配器、组装和重试逻辑 100% 上游。
