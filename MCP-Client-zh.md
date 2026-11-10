# MCP 客户端
通过 Model Context Protocol 接入外部工具服务器。

历史上游参考（0.2.1-rc.4）：[MCP 文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/mcp.md)。上游包 `@deepseek-ai/dsh-mcp-client` 未被 Edge 使用，见下文。上游的 MCP 资源发现与读取（`@deepseek-ai/dsh-mcp-resources`）自 0.29.0 起挂载，见下文“资源”。

## 上游提供了什么

`dsh-mcp-client` 是一个 cordis 插件，将外部 MCP 服务器桥接到 harness 工具系统。它连接 MCP 服务器，发现其工具目录，并将每个工具注册到 `ctx.tools`——从模型的角度看，外部工具和内置工具完全一样。

  - **协议**：基于 `@modelcontextprotocol/sdk`（官方 MCP TypeScript SDK）。
  - **工具注册**：MCP 工具描述通过标准 `ctx.tools.register()` API 解析和注册。
  - **传输方式**：stdio（子进程）和 Streamable HTTP。其 `inject` 依赖包含 stdio 所需的 subprocess 服务。

## 当前 Edge 状态

**已在 0.16.0 实现**（[#186](https://github.com/pawaca/dsh-edge/pull/186)、[#189](https://github.com/pawaca/dsh-edge/pull/189)、[#191](https://github.com/pawaca/dsh-edge/pull/191)–[#203](https://github.com/pawaca/dsh-edge/pull/203)；issue [#113](https://github.com/pawaca/dsh-edge/issues/113)、[#187](https://github.com/pawaca/dsh-edge/issues/187)、[#188](https://github.com/pawaca/dsh-edge/issues/188)、[#190](https://github.com/pawaca/dsh-edge/issues/190)）。Edge 使用自研的 **`edge-mcp-client`**，直接基于 `@modelcontextprotocol/sdk@1.30.0`。上游 `dsh-mcp-client` 的 stdio 传输和 subprocess `inject` 依赖与 Workers 不兼容，因此被替换。

  - **传输** — 仅 Streamable HTTP，通过 Workers `fetch()`（手动重定向模式）。不支持 stdio。
  - **发现** — 分页 `tools/list`（最多 10 页，每个服务器 128 个工具）。工具以 `mcp__<server>__<tool>` 注册到 `ctx.tools`（规范化为 `[A-Za-z0-9_-]`，最长 64 字符，截断时加哈希后缀）。输入 schema 规范化为 DSH 支持的 JSON Schema 子集，并用 `@cfworker/json-schema` 校验。
  - **认证** — 按连接器配置：`none`、`bearer`（令牌经 `CredentialProvider` 存储，API 不回传）或 `oauth`（OAuth 2.1 + PKCE、动态客户端注册、RFC 9728 / RFC 8414 路径感知发现、自动刷新令牌）。OAuth 回调由 Worker 在 `/api/mcp/oauth/callback` 提供。
  - **工具策略** — 按连接器配置：`allow_all`、`read_only`（默认）或 `approve_all`。`read_only` 下，工具声明 `readOnlyHint: true`，或未声明提示且名称匹配 `get_*`、`list_*`、`read_*`、`search_*`、`find_*`、`fetch_*`、`describe_*` 时直接执行；其余走 [审批](Approval-zh)。
  - **Meta-tool 模式** — 会话启动时 MCP 工具总数超过 20 个，Edge 改为注册 `mcp_search` + `mcp_call`，并在系统提示词中加入服务器摘要。`mcp_call` 会按内部工具所属连接器的策略判定。
  - **结果** — 文本、带 `outputSchema` 的 `structuredContent`，以及通过附件管线投影的 PNG/JPEG 图片（MCP 2025-03-26 规范）。错误信息会被清洗和截断。
  - **热替换** — 重新探测服务器会在活跃会话中替换其工具注册，无需重启会话或 DO。dispose 和重新探测时清理过期的 meta-tool 条目。
  - **存储** — 服务器配置与每个服务器的工具目录分 key 存储于 DO storage，带内存缓存。目录上限 128 KB（UTF-8 字节），超限时循环裁剪；旧的内嵌格式透明迁移。
  - **设置 UI** — 独立的 **MCP Connectors** 标签页：添加/删除服务器、认证配置、OAuth 连接、刷新（probe）、工具列表、按连接器的策略选择。

## 资源

从 0.29.0 起（[#364](https://github.com/pawaca/dsh-edge/issues/364)，[#368](https://github.com/pawaca/dsh-edge/pull/368)），probe 结果报告 `resources` 能力的服务器会通过 `McpResourceRuntime` 注册到上游的 `dsh-mcp-resources`，因此只要配置了至少一个这样的服务器，就会提供 `list_mcp_resources`、`list_mcp_resource_templates` 和 `read_mcp_resource`。0.29.0 之前配置的服务器要重新 probe 一次才会提供资源。

  - **请求** — Edge 客户端自己发送 `resources/list`、`resources/templates/list` 和 `resources/read`。每个响应体限制为 1 MiB，传输中一旦超过就失败，因为 SDK 会整体解析响应，而读取结果（包括二进制数据）会保存在会话日志中。不带 cursor 的列表最多跟随 10 页或 1 MiB 的条目，并返回停下处的 cursor。与上游一致，二进制内容只以描述的形式交给模型。
  - **审批** — 资源调用与该连接器的只读工具一样遵循其工具权限，所以只有在 `approve_all` 下才会先询问。
  - **只有资源的服务器** — 没有 tools 能力的服务器会 probe 为空的工具目录，也可以添加。

## 安全

  - **SSRF 防护** — 拦截私有 IPv4/IPv6 段、IPv4 映射 IPv6（`::ffff:<私有地址>`）、链路本地 `fe80::/10`，以及 `.internal` / `.local` / `.localhost` 主机名，并规范化 FQDN 末尾的点。开发用途允许 `localhost`、`127.0.0.1`、`::1`。拒绝 HTTP 重定向。OAuth 发现和令牌子请求经过同样的防护。
  - **凭据** — bearer 令牌和 OAuth 令牌遵循与 `DEEPSEEK_API_KEY` 相同的凭据安全规则：通过凭据 provider 存储，从配置读取和 PUT 载荷中剥离。
  - **审批** — MCP 工具继承 Edge 审批闸门，见 [审批](Approval-zh)。

## 限制

| 限制 | 值 |
|---|---|
| 探测超时 | 30 秒 |
| 工具调用超时 | 60 秒（可按连接器覆盖） |
| 每服务器工具数 | 128 |
| `tools/list` 页数 | 10 |
| 目录大小 | 128 KB |
| 工具描述长度 | 512 字符 |
| Meta-tool 阈值 | > 20 个工具 |
| resources 响应 | 1 MiB |
| 不带 cursor 的资源列表 | 10 页或 1 MiB |

## Cloudflare 支撑

| 传输 | 平台 | 计划 | 状态 |
|---|---|---|---|
| Streamable HTTP | Workers `fetch()` | 免费 | ✅ 使用中 |
| stdio | Cloudflare Containers — 启动 MCP 服务器进程 | 付费 | 未实现 |

## 架构总结

| 组件 | 类别 | 状态 |
|---|---|---|
| `edge-mcp-client` | **替换** | ✅ 基于官方 MCP SDK 的 Edge 自有客户端 |
| 上游 `dsh-mcp-client` | — | 未安装（stdio / subprocess `inject`） |
| HTTP 传输 | **复用** | ✅ Workers `fetch()` |
| stdio 传输 | **替换** | 未实现 — 需要 Containers（付费） |
| 工具注册 | **复用** | ✅ 标准 `ctx.tools` API |
| 认证（bearer / OAuth 2.1） | **Edge** | ✅ `CredentialProvider` + Worker OAuth 回调 |
| 工具策略 + 审批 | **Edge** | ✅ 基于 `tools/pre-execute` 的按连接器策略 |
| 资源 | **复用** | ✅ 上游 `dsh-mcp-resources`，运行在 Edge 自有、按字节限额的请求上（0.29.0） |

> **关键观察**：从模型角度看，MCP 工具就是普通的 `ctx.tools` 条目——与内置工具走同一条管线，包括审批。Edge 自己负责的是 Workers 安全的客户端、连接器配置与认证、SSRF 加固以及目录扩展。

## TODO

> **通过 Containers 支持 stdio MCP 服务器。** 没有 HTTP 端点的服务器需要 Cloudflare Containers 作为本地进程运行（付费计划，见 [子进程](Subprocess-zh)）。
