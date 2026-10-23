# 用户设置
上游命名空间设置系统在 Edge 中的适配。

> 上游参考：[用户设置](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/settings)

## 上游提供了什么
自上游 0.2.0 起，设置变为**插件配置表单**。`ctx.settings`（`SettingsForms`）把启动器配置档中每个活动条目的实时（volatile）Config 字段投影为一个表单命名空间，以条目 id 命名。表单描述符包含解析后的值、继承值、显式覆盖值和一个乐观修订号。`update` 合并字段，`replace` 先把实时字段重置为继承配置，`mutate` 按路径修改单个字段，并保留客户端没有回传的 secret；每次写入都会校验整个 Config，并拒绝过期的修订号。配置编辑器通过 Cordis 补丁把修改持久化到磁盘上的配置档，`settings/document-updated` 通知界面刷新。

0.2.0 之前，插件通过 `ctx.settings.register()` 在抽象的 `SettingsProvider` 接缝上注册命名空间，由它持久化一份文档（桌面端为 `dsh-settings-file`）。上游在 0.2.0 中移除了这个提供者。

## Edge 改了什么

### **Edge 自有**设置服务（0.19.0）
Edge 没有启动器配置档、没有 Loader，也没有磁盘，因此自 0.19.0 起（[#244](https://github.com/pawaca/dsh-edge/pull/244)）自己以 `EdgeSettings`（`src/edge-settings.ts`）提供 `ctx.settings` 接缝：

  - **存储** — Durable Object KV 中 `dsh-edge:settings-document` 下的一份 JSON 文档，与 0.18 的 `DurableObjectSettingsProvider` 使用同一个键，因此已存的设置原样保留。
  - **命名空间** — Edge 代码为每个命名空间注册 schema 和可选的 `base`。值按 schema 默认值 → `base` → 所有者自己的部分依次解析。
  - **写入** — 设置页发出的 `update`/`replace`/`mutate` 按 schema 校验，所有命名空间的写入串行执行（它们共用一份文档），`expectedRevision` 过期时以上游的 `SettingsConflictError` 拒绝，然后用一次 `storage.put()` 持久化，并发出 `settings/document-updated`。
  - **实时字段** — volatile Config 字段以其普通值提供，与上游 `SettingsForms` 一致。
  - **Secret** — 每个描述符中都会脱敏。
  - **设置页** — 挂载上游设置控制器时报告 `hasDocument: false`，因此页面不会提供在 Workers 上只会失败的"打开配置文件"操作。

### 设置命名空间
| 命名空间 | 所属文件 | 内容 |
|---|---|---|
| `edge-runtime` | `runtime-settings.ts` | `bashRouting`（`auto` / `light` / `container`，默认 `auto`）和 `containerSleepMinutes`（5 / 10 / 30，默认 10）；修改对下一条命令生效，无需重启（0.18.0，#227、#228） |
| `agent-presets` | `agent-presets.ts` | `default`，新 session 使用的 preset（默认 `standard`），由设置 → Agent presets 写入并按 Edge preset id 校验（0.18.0，#240）；见 [Agent Presets](Agent-Presets-zh) |
| `edge-approval` | `approval-policy.ts` | `mode`（`ask` / `never`，默认 `never`），控制 `web_fetch` 和 MCP 工具调用的审批 |
| `bash-sandbox` | `edge-shell-settings.ts` | 上游的 Shell 卡片：`timeoutMs`（默认 `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS`，不能超过 `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS`）和 `maxOutputBytes`（默认 64,000，范围 1 KiB 到 1 MiB），按命令读取（0.29.0，#370）；见 [Bash](Bash-zh) |
| `edge-tools` | `edge-tool-settings.ts` | `sessionQuery`（默认关闭），即 Settings → DSH Edge → 可选工具中上游会话查询工具的开关，也可通过 `GET`/`PUT /api/tool-settings` 修改（0.29.0，#367）；见[会话查询](Session-Query-zh) |
| `llm-deepseek` | `edge-llm-settings.ts` | DeepSeek API key 提供者的实时配置，在 Models 页面编辑（0.19.0） |
| `ui-chat`、`ui-conversation`、`locale`、`ui-theme`、`ui-settings-general`、`ui-settings` | `edge-client-settings.ts` | 随附网页客户端插件的 host 侧 `Config`（0.19.0） |

**DeepSeek 提供者（`llm-deepseek`）。** 上游 0.2.0 的提供者从 Loader 中按其 Loader 条目 id 获取实时配置。Edge 直接挂载 `dsh-llm-deepseek-api-key`，因此自己注册 `llm-deepseek`，以部署的配置值作为 `base`，把提供者的 fiber 命名为该条目，并把每次保存的修改提交给正在运行的提供者。这正是 0.18 保存 Models 页面修改的那一部分，因此这些修改继续生效。启动时，如果保存的 Base URL 是 DeepSeek 旧的 OpenAI 兼容根地址（`https://api.deepseek.com`、`/v1`、`/beta`），会被一次性改写为 `https://api.deepseek.com/anthropic`（[#246](https://github.com/pawaca/dsh-edge/pull/246)）；见 [LLM 流式](LLM-Streaming-zh)。

**网页客户端插件。** 上游以每个浏览器插件的 Web 组合条目 id 提供其 host 侧 `Config`。Edge 的网页客户端是静态组装的，没有 Loader，因此 Edge 以相同的 id 注册相同的 schema：主题、语言、对话视图、忙碌时发送行为、预览提示和开发者工具。`ui-chat` 的 base 为 `linkOpening: 'new-tab'`，因此对话中的链接仍像 0.19 之前一样在浏览器新标签页中打开。如果随附的客户端插件新增了实时设置却没有注册，测试会失败。

0.18 的 `ui-onboarding` 命名空间已移除。

新 session 的默认模型**不是**设置命名空间。它由上游的 `agentDefaultModel` 接缝保存，Edge 以 `EdgeAgentDefaultModel` 实现，存放在 DO KV（`dsh-edge:agent-default-model`）。与上游一致，任一 session 中最近选择的模型成为新 session 的默认模型；`DEEPSEEK_MODEL` 仅在所有者首次选择前生效，保存失败时保留原默认值（0.18.0，#240）。

## Edge 没有改什么

  - 用 schemastery 校验每次写入
  - 设置页使用的 describe/update/replace/mutate 操作和乐观修订号
  - Secret 角色处理——secret 值从不出现在响应中
  - 设置页及其表单——上游客户端代码
  - 上游 `Config` schema——Edge 注册的是已发布的 schema，而不是副本

## 性能特征

### 设置读写
设置文档在 DO 初始化时加载一次并缓存在内存中。读取是 O(1) 的缓存读取。写入将完整文档序列化为单次 `storage.put()` 调用。由于设置变更不频繁（用户通过 UI 发起），单文档方式没有实际性能问题。

## 架构总结
| 组件 | 分类 | Edge 代码 |
|---|---|---|
| 设置服务（`ctx.settings`） | **替换**（0.19.0） | `EdgeSettings`——一份 DO KV 文档、命名空间注册、describe/update/replace/mutate |
| DeepSeek 提供者设置 | **适配**（0.19.0） | `edge-llm-settings.ts`——由 Edge 提供原本由 Loader 提供的 `llm-deepseek` 命名空间 |
| 网页客户端设置 | **适配**（0.19.0） | `edge-client-settings.ts`——以条目 id 注册上游客户端 `Config` schema |
| 设置控制器 | **复用** | 上游，报告 `hasDocument: false` |

> **关键观察**：上游 0.2.0 把设置绑定到启动器配置档和 Loader，而 Workers 两者都没有。Edge 保留了设置页、schema 和操作契约，只替换值的存放位置：一份 Durable Object 文档，使用早期版本已经在用的键。
