# 权限预设
上游权限预设和工具审批系统在 Edge 中的适配。

上游参考：[权限预设](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/permission-presets)

## 上游提供了什么

权限预设层（`ctx.permissionPresets`）将两个独立的执行控制——沙箱模式和审批策略——打包成命名预设，客户端作为单一权限选择器呈现。

  - **PermissionPresetService** — 从实际旋钮值解析生效的预设，通过各旋钮的规范 setter 切换预设。
  - **内置预设** — `workspace-write`（默认，限制为工作区写入）和 `danger-full-access`（不受限制）。
  - **审批策略** — 逐工具的审批门控，用户在工具执行前确认或拒绝。
  - **沙箱模式** — 将文件系统写入限制在工作区目录内。

该服务是可选的——不影响 agent loop。预设切换通过 `permission/preset` 事件记录意图；实际行为变更通过沙箱和审批服务独立流转。

## Edge 当前状态

### 未实现 无权限预设
`PermissionPresetService` 未安装，它所在的包也不是 Edge 的依赖。它切换的是上游 shell/subprocess 栈的沙箱模式，而 Edge 没有安装这一栈：0.18.0 的 Linux 容器通过 bash 工具分流到达（见 [子进程](Subprocess-zh)），不经过 `dsh-subprocess`。没有沙箱模式执行。客户端的权限行（`dsh-client-ui-permission-presets`）在 Web 包中，但它读取 `permission` 设置命名空间，而 Edge 没有注册该命名空间，因此这一行显示为不可用，而不是提供预设。自 0.16.0 起，Edge 通过自有的 `tools/pre-execute` 策略对 `web_fetch` 和 MCP 工具提供审批；其他工具自动批准。见 [审批](Approval-zh)。

作用于工作区的工具保持自动批准，这是对单用户自托管部署模型的刻意简化：工作区已经在 Durable Object 的 Computer VFS 中隔离。只有访问 DO 外部的工具（网页抓取、外部 MCP 服务器）需要审批。

### 相关：dsh-sandbox
`dsh-sandbox` 是未打补丁的间接依赖（早先为 Workers 打的补丁已在 [#125](https://github.com/pawaca/dsh-edge/pull/125) 中移除）。没有安装 `ctx.sandbox` 服务，Edge 也从不调用 `canonicalPath()` 或 `writableRoots()`；工作区隔离来自 Computer VFS，在 Container 部署上还有容器边界。见 [沙箱](Sandbox-zh)。

## 架构总结

| 组件 | 分类 | Edge 状态 |
|---|---|---|
| PermissionPresetService | 缺失 | 未安装——所有工具自动批准 |
| 审批策略 | Edge 自有 | `web_fetch` 和 MCP 工具经 Edge `tools/pre-execute` 策略审批（0.16.0）——见 [审批](Approval-zh) |
| 沙箱模式 | 缺失 | 使用 VFS 隔离（Container 部署上还有容器边界）替代 |
| 权限行（客户端） | 复用 | 在 Web 包中；因未注册 `permission` 命名空间而显示为不可用 |

> 
  **关键观察**：Edge 的单用户部署模型使交互式权限审批不必要——部署者就是唯一的用户。文件系统隔离由 Computer VFS 在平台层提供，而非上游沙箱服务。如果出现多用户或共享部署场景，可以安装权限预设系统来提供逐 session 的工具审批控制。

## TODO

> 
  **评估共享部署场景下的权限预设。**如果 Edge 未来支持多用户访问，应安装 `PermissionPresetService` 以让每个用户控制工具审批级别。客户端权限行已在 Web 包中——服务端服务及其 `permission` 设置命名空间是缺口。
