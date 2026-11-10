# Web 访问

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 保留 Workers 原生 fetch、每跳 URL 检查和现有 strictly-public 平台标记。URL 检查不解析或固定 DNS。公网抓取通过有界 staging 验收；解析到私网的 DNS 边界仍未验证，也不代表每个搜索提供方都完成了线上验收。

上游 web 搜索和页面抓取能力在 Edge 中的适配。

上游参考：[Web 访问文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web)

## 上游提供了什么

Web 访问子系统为模型提供两个从互联网获取信息的工具：

  - **`web_search`** — 向配置的提供者发送搜索查询，返回答案摘要 + 排序的来源 URL。支持多查询（每次工具调用最多 5 个并发查询）。
  - **`web_fetch`** — 获取 URL 的完整内容，将 HTML 转换为模型可读文本，截断到可配置的字符上限。处理重定向、被阻止的 URL 和内容类型检测。

三个包组成该能力：

  - **WebRuntime**（`ctx.web`）— 搜索和抓取的提供者注册表能力接缝。
  - **DeepSeekWebSearch** — 调用 DeepSeek 搜索 API 的搜索提供者。
  - **ToolWeb** — 注册模型工具。`{ search: boolean, fetch: boolean }` 控制暴露哪些工具。

## 当前 Edge 状态：两个工具均已启用

`web_search` 和 `web_fetch` 均已安装并运行。

### Web 搜索（自 v0.3.0）

`installEdgeWebSearch()` 安装全部三个包，配置 `{ search: true, fetch: true }`：

  - `WebRuntime` — 搜索和抓取提供者设为 DeepSeek
  - `DeepSeekWebSearch` — 可通过 `DEEPSEEK_SEARCH_BASE_URL` 环境变量配置 base URL
  - `ToolCallTimeoutPolicy` — 强制执行单次调用超时
  - `ToolWeb` — `web_search` 和 `web_fetch` 工具均已注册

### Web 抓取（自 v0.8.0）

在 [#118](https://github.com/pawaca/dsh-edge/pull/118) 中启用。上游 `web_fetch` 工具在 Workers 上原生运行：

  - **HTTP 客户端**：Workers 内置 `fetch()` API 处理重定向和内容类型。
  - **HTML 转文本**：上游的 `dsh-web-fetch-http` 转换器（基于 Turndown）是纯 JS，通过 Workers 兼容性 patch 在 Worker 运行时中运行。
  - **URL 验证**：上游 URL 验证器阻止私有/本地网络访问。`web_fetch` 对 SSRF 敏感目标报告 `WEB_BLOCKED_URL` 错误。
  - **审批**（0.16.0）：`web_fetch` 受 Edge 全局审批模式控制——`never`（默认）或 `ask`。见 [审批](Approval-zh)。
  - **内容限制**：可配置的字符上限。

## Edge 没有改什么

  - WebRuntime 能力接缝（提供者选择、取消、错误处理）
  - DeepSeek 搜索提供者实现
  - `web_search` 工具 schema、多查询支持、来源格式化
  - `web_fetch` 工具 schema、HTML 转换、URL 阻止
  - ToolCallTimeoutPolicy 执行

## 性能特征

### 搜索延迟

每次 `web_search` 调用向 DeepSeek 搜索 API 发 HTTP 请求。延迟由外部 API 响应时间决定（通常 500ms–2s）。一次工具调用内的多个查询并发执行（最多 5 个）。

### 抓取延迟

每次 `web_fetch` 调用通过 Workers `fetch()` 发 HTTP 请求，将 HTML 转换为文本并截断。延迟取决于目标站点的响应时间。复杂页面（SPA、JS 渲染内容）仅返回服务端渲染的 HTML，不包含客户端渲染内容。

### DeepSeek 搜索与抓取 API（0.27.0，需手动开启）

自 [#327](https://github.com/pawaca/dsh-edge/pull/327) 起，Edge 还挂载了上游的 `dsh-web-deepseek-api`，把搜索和抓取交给 DeepSeek 自己的 Search 和 Fetch API（默认地址 `https://api.deepseek.com/v1/tools`）。所有者在网页搜索卡片（设置 → Built-in plugins → Settings，上游的 `client-ui-settings-web-search`）上打开“Use the new Web Search API”即可切换，设置保存在 Edge 注册的两个命名空间 `web` 和 `web-deepseek-api` 中。

  - **默认关闭。** 这些 API 可能与模型 token 分开计费，并需要相应权限，所以默认仍用 Messages 搜索、由 Worker 抓取；两者都保持挂载并可选择。
  - **抓取不再经过 Worker。** 打开后由 DeepSeek 抓取网页，Worker 只发送目标 URL，缩小了 SSRF 面和出站流量，也不再发起辅助模型请求。
  - **凭据。** 每次操作都通过凭据接缝解析 Models 页面存储的 DeepSeek 密钥（`DEEPSEEK_API_KEY`），不存储任何新内容。设置中不接受明文 `apiKey`，因为设置以明文存储；`apiKeyEnv` 不能指向其他 `DEEPSEEK_*`、`MCP_TOKEN_*` 或 `DSH_EDGE_*` 键。
  - **目标地址。** 地址必须是不含凭据、查询参数或片段的 HTTP(S) URL，插件在访问目标之前会拒绝重定向。
  - **校验。** `web` 只接受 Edge 挂载的四个服务商；存储的设置一旦不再通过校验，会在启动时被丢弃，而不会让实例失败。已用记录型替身服务测试，尚未对 `api.deepseek.com` 实测。

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| WebRuntime | 复用 | ✅ 已安装 |
| DeepSeekWebSearch | 复用 | ✅ 已安装 |
| ToolWeb | 复用 | ✅ `{ search: true, fetch: true }` |
| `web_search` | 复用 | ✅ 运行中 |
| `web_fetch` | 复用 | ✅ 运行中（Workers 兼容 patch） |
| `dsh-web-deepseek-api` | 复用 | ✅ 已安装（0.27.0），所有者切换后才启用 |

## TODO

> **评估 Browser Rendering 用于富页面内容。**对于 Workers `fetch()` 无法处理的 JS 渲染页面，Cloudflare 的 Browser Rendering API 提供无头 Chromium。需要 Workers Paid plan。需要自定义 `WebFetchProvider` 来渲染页面并提取文本。
