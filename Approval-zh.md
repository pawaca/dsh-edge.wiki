# 审批
上游用户审批子系统在 Edge 中的适配。

上游参考：[Approval](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/approval)

## 上游提供了什么

审批子系统（`ctx.approval`）在工具执行前要求用户明确同意。它以失败关闭模型回答"这个操作能否继续"：

  - **ApprovalService** — 通过组合的应答器（UI 通道用于人工输入，ACP 桥接用于自动化）分发审批请求。
  - **四种结果** — `allowed-once`（允许）、`rejected`（拒绝）、`cancelled`（撤回）、`unavailable`（无应答器）。只有 `allowed-once` 允许操作。
  - **会话策略** — `'ask'`（默认，委托给应答器）或 `'never'`（拒绝所有，用于无头/CI 环境）。策略作为 `approval/policy` 会话事件持久化。
  - **审计轨迹** — 会话日志中的 `approval/asked` 和 `approval/decided` 事件，对模型不可见。

## 当前 Edge 状态

**已在 0.16.0 实现**（[#185](https://github.com/pawaca/dsh-edge/pull/185)）。会话上下文中安装了上游 `dsh-user-approval` 服务（会话策略 `'ask'`），上游 `dsh-client-ui-approval` 插件已加入 Web 客户端 boot graph。审批提示会接管输入框，提供 **允许一次** / **拒绝** 两个选项。

哪些工具需要审批由 **Edge 自有的 `tools/pre-execute` 监听器** 决定，而不是上游权限预设：

  - **`web_fetch`** — 遵循 Edge 全局审批模式：`never`（默认，不询问直接执行）或 `ask`（每次询问）。模式通过 `dsh-settings`（命名空间 `edge-approval`）存储，经 `GET`/`PUT /api/approval-mode` 暴露，并可在 **设置 → DSH Edge → Web fetch tools** 中切换。默认值在 [#200](https://github.com/pawaca/dsh-edge/pull/200) 中从 `ask` 改为 `never`，因为 MCP 审批已改由按连接器策略控制。
  - **MCP 工具（`mcp__*`）和 `mcp_call`** — 遵循按连接器的 MCP 工具策略（`allow_all` / `read_only` / `approve_all`），与全局模式无关。见 [MCP 客户端](MCP-Client-zh)。
  - **其他所有工具**（文件、bash、goal 等）— 不受审批控制，与之前一样无需确认直接执行。

## Cloudflare 支持能力

不需要额外的 Cloudflare 产品。审批请求与响应通过现有会话 WebSocket 传输（`approval/requested` / `approval/resolved` 帧）。所有计划均可用。

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| ApprovalService | ✅ 已安装 | 上游 `dsh-user-approval`，会话策略 `'ask'` |
| 审批 UI | ✅ 已包含 | 上游 `dsh-client-ui-approval`；允许一次 / 拒绝 |
| 审批判定 | ✅ Edge 自有 | `tools/pre-execute` 监听器：`web_fetch` 按全局模式，MCP 按连接器策略 |
| 全局模式设置 | ✅ 已实现 | 通过 `dsh-settings` 和设置 UI 切换 `ask` / `never` |
| 审计事件 | ✅ 上游 | 会话日志中的 `approval/asked` / `approval/decided` |
| 权限预设 | 未安装 | 见 [权限预设](Permission-Presets-zh) |

> **关键观察**：Edge 只对访问 Durable Object 外部的工具做审批——网页抓取和外部 MCP 服务器。作用于 DO 自身 Computer VFS 的工具保持无需审批，与单 owner 模型一致。

## TODO

> **更丰富的审批选项。** v1 只提供允许一次 / 拒绝。针对工具或连接器的"始终允许"，以及对更多工具类别做审批，需要扩展 Edge 策略或引入上游 [权限预设](Permission-Presets-zh)。
