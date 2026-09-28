# 沙箱
上游进程沙箱和文件效果策略系统在 Edge 中的适配。

上游参考：[Sandbox](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/sandbox)

## 上游提供了什么

沙箱子系统将子进程参数包装在文件效果策略中。分三层：

  - **dsh-sandbox** — 抽象接缝，定义 `ctx.sandbox.confine(argv, policy)` 和升级词汇表。三种文件效果模式：只读、workspace 写入、危险完全访问。
  - **dsh-sandbox-local** — 平台实现：Linux bwrap/Landlock、macOS Seatbelt、Windows ACL token。
  - **消费者** — `dsh-bash-sandbox` 和 `dsh-pwsh-sandbox` 在执行前通过沙箱包装 shell 命令。

沙箱还提供 `canonicalPath()`（通过 `node:fs.realpathSync` 解析符号链接）和 `writableRoots()`（计算允许写入的目录，包含 `os.tmpdir()`）。

## Edge 改了什么

### 不再打补丁
Edge 过去给 `dsh-sandbox` 打补丁，移除它的 `node:fs`（`realpathSync`）和 `node:os`（`tmpdir`）导入。该补丁在升级到上游 0.1.2-rc.1 基线时被移除（[#125](https://github.com/pawaca/dsh-edge/pull/125)），当前补丁集中没有 `dsh-sandbox` 补丁。该包仍是依赖（上游 `dsh-fs`、`dsh-tool-fs` 和 `dsh-subagent` 会导入它），在启用 `nodejs_compat` 标志的 Worker 中不经修改即可加载。Edge 自身代码从不调用 `canonicalPath()` 或 `writableRoots()`。

### 未安装沙箱服务
Edge 没有安装 `ctx.sandbox` 服务或任何沙箱后端（`dsh-sandbox-local`），也没有安装 `dsh-bash-sandbox` 消费者。

`EdgeFileSystem` 报告 `sandboxMode` 为 `undefined`，表示无沙箱执行。Edge 唯一提供的沙箱形态的值是私有的 `sandboxPolicy`：`{ workspaceRoot: '/workspace' }`，只在隔离的 context 中提供给 workspace-files 控制器，用于告知其回退 workspace 根目录；它刻意不作为进程限制策略向其他插件公布。

### 由运行时提供限制
限制来自命令所在的运行时，而不是 `ctx.sandbox`：

  - **轻量 shell**（所有部署）：just-bash 在 V8 isolate 中运行——Durable Object 内（Direct）或 Dynamic Worker 中（Isolated）——没有原生进程，也没有 Computer workspace 之外的文件系统。
  - **Linux 容器**（0.18.0，"+ Work on code projects"）：原生程序在附加到实例 Durable Object 的 Cloudflare Container 中运行。容器不会收到 Edge 凭据，可直接访问互联网，看到的 workspace 文件保留在 Durable Object 中并挂载到 `/workspace`；容器里的其他内容属于容器自身，不会持久化。容器内不施加逐命令的文件效果策略：命令可以写入容器自身文件系统允许的任何位置。

## Edge 没有改什么

  - 沙箱升级词汇表和审批编排
  - `SandboxPolicy` 解析链
  - `ConfinedArgv` 结果分类（拒绝签名、运行器失败规则）

## 安全模型对比

| 方面 | 上游（Node.js） | Edge（轻量 shell） | Edge（Linux 容器） |
|---|---|---|---|
| 进程隔离 | 每个命令 bwrap/Landlock/Seatbelt/ACL | V8 isolate — 无原生进程 | 容器边界包住所有命令 |
| 文件系统范围 | 每个子进程的文件效果策略 | 仅 Computer workspace | 容器文件系统；只有 `/workspace` 与 Durable Object 共享并持久化 |
| 写入限制 | 通过沙箱模式按命令配置 | 所有写入经过 workspace | 容器内无逐命令策略 |
| 网络与凭据 | 宿主进程环境 | 无网络命令 | 可访问互联网，无 Edge 凭据 |
| 符号链接解析 | `realpathSync.native()` | 不由沙箱解析 | 真实 Linux 符号链接；指向 `/workspace` 之外的链接不在 bash 路由考虑范围内 |

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| dsh-sandbox 接缝 | 依赖，未打补丁 | 由上游 fs/subagent 包加载；补丁已在 #125 移除 |
| 沙箱服务 | 未安装 | V8 isolate（轻量 shell）或容器边界（Linux 容器） |
| EdgeFileSystem.sandboxMode | 覆写 | 返回 `undefined` — 无进程级沙箱 |

> 
  **关键观察**：上游沙箱存在的目的是限制原生子进程。自 0.18.0 起 Edge 确实会运行原生程序，但它们在 Linux 容器中运行，容器本身就是边界：不持有 Edge 凭据，只与 Durable Object 共享 `/workspace`。`ctx.sandbox` 接缝仍无人提供，因此上游的文件效果模式（只读、workspace 写入）不会应用于容器命令。

## TODO

> 
  **评估容器级文件效果策略。**Linux 容器已就位（0.18.0，[#98](https://github.com/pawaca/dsh-edge/issues/98)），一个感知容器的沙箱后端可以把上游 `ctx.sandbox.confine()` 的文件效果模式应用于容器命令。
