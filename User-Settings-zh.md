# 用户设置
上游命名空间设置系统在 Edge 中的适配。

> 上游参考：[用户设置](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/settings)

## 上游提供了什么
设置系统按命名空间组织配置。每个插件通过 `ctx.settings.register()` 注册 schemastery schema，获得 `SettingsScope` 句柄用于 get/watch/update/replace。值通过三层解析：schema 默认值 → 组合基础层 → 用户覆盖层。抽象的 `SettingsProvider` 接缝（`ctx.settings`）处理文档持久化；设置服务处理命名空间注册、schema 验证和变更事件。

## Edge 改了什么

### **直接复用** 设置服务
上游设置服务（`ctx.settings`）原封使用。命名空间注册、三层解析、`get()`/`watch()`/`update()`/`replace()` 和变更事件（`settings/document-updated`、`settings/updated`）完全是上游代码。

### **替换件** 设置提供者 → DO KV
`DurableObjectSettingsProvider` 继承上游 `SettingsProvider` 抽象类。将整个设置文档作为单条 DO KV 条目持久化在 `dsh-edge:settings-document`。实现 `load()`（启动时从 KV 读取）和 `persist()`（变更时写入 KV）。报告 `writable: true`，因此设置修改可在运行时生效，无需重新部署。

### Edge 注册的设置命名空间
Edge 自有代码通过同一个上游 `ctx.settings.register()` API 注册以下命名空间，因此它们共享上述提供者、校验和变更事件：

| 命名空间 | 所属文件 | 内容 |
|---|---|---|
| `edge-runtime` | `runtime-settings.ts` | `bashRouting`（`auto` / `light` / `container`，默认 `auto`）和 `containerSleepMinutes`（5 / 10 / 30，默认 10）；修改对下一条命令生效，无需重启（0.18.0，#227、#228） |
| `agent-presets` | `agent-presets.ts` | `default`，新 session 使用的 preset（默认 `standard`），由设置 → Agent presets 写入并按 Edge preset id 校验（0.18.0，#240）；见 [Agent Presets](Agent-Presets-zh) |
| `edge-approval` | `approval-policy.ts` | `mode`（`ask` / `never`，默认 `never`），控制 `web_fetch` 和 MCP 工具调用的审批 |
| `ui-onboarding` | `session-store.ts` | 无类型的对象命名空间（接受任意值），上游 Web 客户端从中读取引导状态 |

直接安装的上游插件会注册各自的命名空间，例如 `dsh-llm-deepseek` 注册的 `llm-deepseek`。

新 session 的默认模型**不是**设置命名空间。它由上游的 `agentDefaultModel` 接缝保存，Edge 以 `EdgeAgentDefaultModel` 实现，存放在 DO KV（`dsh-edge:agent-default-model`）。与上游一致，任一 session 中最近选择的模型成为新 session 的默认模型；`DEEPSEEK_MODEL` 仅在所有者首次选择前生效，保存失败时保留原默认值（0.18.0，#240）。

## Edge 没有改什么

  - 命名空间注册和 schema 验证
  - 三层解析（默认值 → 基础层 → 用户层）
  - 命名空间内的序列化写入顺序
  - 变更事件语义（`settings/document-updated` vs `settings/updated`）
  - Settings RPC（describe/update/replace/mutate）——由 apiproxy 处理
  - Secret 角色处理——secret 值从不出现在响应中

## 性能特征

### 设置读写
设置文档在 DO 初始化时加载一次并缓存在内存中。读取是 O(1) 的缓存读取。写入将完整文档序列化为单次 `storage.put()` 调用。由于设置变更不频繁（用户通过 UI 发起），单文档方式没有实际性能问题。

## 架构总结
| 组件 | 分类 | Edge 代码 |
|---|---|---|
| 设置服务 | **复用** | 上游——命名空间注册、解析、事件 |
| DurableObjectSettingsProvider | **替换** | 约 30 行——继承 SettingsProvider，持久化到 DO KV |

> **关键观察**：设置提供者是教科书式的最小替换件——继承上游抽象类，实现两个方法（`load` 和 `persist`），其余全部委托给上游。整个设置 UI、命名空间系统和验证都是上游的。
