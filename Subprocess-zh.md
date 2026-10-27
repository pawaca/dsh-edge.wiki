# 子进程
0.18.0 通过 Linux 容器实现（[#98](https://github.com/pawaca/dsh-edge/issues/98)）：在 Workers Paid 上，"+ Work on code projects" 能力让模型通过 bash 工具运行原生程序（git、node、npm、python3）。上游的 `dsh-subprocess` 接缝本身仍未安装。

上游参考：[子进程](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subprocess)

## 上游提供了什么

子进程子系统（`ctx.subprocess`）管理子进程执行，支持显式 I/O 处置、资源限制和树级终止。由两部分组成：

  - **Service Definition**（`dsh-subprocess`）— 能力接缝：`spawn()`、`spawnTerminal()`、可执行文件解析、受管的 `DSH_*` 环境命名空间。
  - **Service Provider**（`dsh-subprocess-local`）— 使用 `node:child_process` 的 Node.js 实现。

关键设计：接缝不施加默认值——每个 I/O 处置（pipe/inherit/collect）、限制和目录都是显式的。终止是树级的：SIGTERM → 宽限期 → SIGKILL 跨整个进程树。`waitForExit()` 在返回前观察所有子孙进程。

## Edge 当前状态

`dsh-subprocess` 和 `dsh-subprocess-local` 均未安装，也没有插件提供 `ctx.subprocess`。Edge 的运行时目录（`runtime-provider.ts`）预留了 `subprocess` 能力层，但没有任何 provider 提供它。

原生程序通过另一条路径到达：**bash 工具被路由到 Linux 容器**。0.18.0 新增（[#217](https://github.com/pawaca/dsh-edge/pull/217)、[#218](https://github.com/pawaca/dsh-edge/pull/218)、[#219](https://github.com/pawaca/dsh-edge/pull/219)、[#226](https://github.com/pawaca/dsh-edge/pull/226)）：

  - **容器**：附加到实例 Durable Object 的 Cloudflare Container（`basic` 实例类型，单实例），通过 `@cloudflare/computer` 的 `CloudflareContainerBackend` 操作。镜像 `docker.io/pawaca/dsh-edge-computer:<version>` 基于 Debian，包含 git、node 22、npm、python3、ripgrep、curl、jq、make 以及归档工具（bzip2、xz、zstd、zip、unzip）；每个版本都会发布对应镜像。
  - **文件**：workspace 文件保留在 Durable Object 中。容器内的 Computer 守护进程（`computerd`）把它们挂载到 `/workspace`，因此停止或替换容器不会丢失文件。只有 `/workspace` 会持久化。
  - **凭据与网络**：容器可以访问互联网（供包管理器和 git 使用），但不会收到任何 Edge 凭据。
  - **生命周期**：容器在第一条需要它的命令时启动，空闲一段时间后休眠（默认 10 分钟；设置中可选 5、10 或 30）。下一条 Linux 命令约 5 秒唤醒它。**Sleep now** 会停止它，除非有命令正在运行。
  - **并发**：容器内同时最多运行 2 条命令；所有 session 和 subagent 共享同一个容器，后来的命令排队等待空位（等待时间以 `queuedMs` 报告）。

**逐命令路由**（[#221](https://github.com/pawaca/dsh-edge/pull/221)、[#223](https://github.com/pawaca/dsh-edge/pull/223)、[#224](https://github.com/pawaca/dsh-edge/pull/224)）：每条命令默认在轻量 shell（just-bash）中运行，除非它需要只有 Linux 才有的程序，此时在容器中运行。轻量 shell 无法运行的命令，若未改动任何文件，会在容器中重跑（`retriedFromLight`）；若已改动文件，则报告为 `lightShellMiss` 而不重跑。重跑与原命令共享同一个超时。路由策略和工具的 `linux` 参数见 [Bash](Bash-zh)。

没有容器的部署（Free/Direct、Paid/Isolated）仍只有 just-bash，无法运行编译的二进制文件、语言运行时、包管理器或构建工具。

## Cloudflare 产品支持

| 产品 | 能力 | 所需计划 |
|---|---|---|
| **Cloudflare Containers** | 自 0.18.0 起用于 "+ Work on code projects" 能力：附加到实例 Durable Object 的 Linux 容器，通过 bash 路由到达。 | Workers Paid |
| Cloudflare Computer | 提供 Edge 的 workspace、just-bash 接入的后端接口（Edge 自己的 `DirectShellBackend`、Computer 的 `WorkerShellBackend`），以及在容器中执行命令的 Container 后端和 `computerd`。自 0.31.0 起两者都是 0.7.0，Edge 使用由平台调度的 `LegacyContainerBackend`：Computer 较新的 `ContainerBackend` 需要 `durable_object` 调度策略，这要求新的 Durable Object 类，会把每个实例已存储的数据留在旧类中（[#385](https://github.com/pawaca/dsh-edge/issues/385)）。 | Free（已包含） |

**为何不走上游接缝**：上游让模型使用原生程序的入口是 bash 工具，而不是 `ctx.subprocess`。把 bash 命令路由到容器，模型无需 `ContainerSubprocessProvider` 就能使用真正的 Linux 程序。容器中每条命令都运行到结束；它不向其他插件暴露 `spawn()`、`spawnTerminal()`、长生命周期进程或树级终止。

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| SubprocessService（`ctx.subprocess`） | 缺失 | 未安装 |
| just-bash shell | 替换 | 所有部署上的轻量 shell |
| 容器执行 | 替换 | 0.18.0 已实现——`CloudflareContainerBackend`，通过 bash 路由到达（Paid，"+ Work on code projects"） |

> **关键观察**：Edge 没有安装子进程接缝，也补上了子进程的实际能力缺口。原生程序在 bash 工具背后的 Linux 容器中运行，文件和文本工作留在轻量 shell。直接调用 `ctx.subprocess` 的上游插件在 Edge 上仍没有 provider。

## TODO

> **剩余缺口：上游接缝无人提供。**需要 `spawn()`/`spawnTerminal()` 或长生命周期进程的功能——[PTY 会话](PTY-Session-zh)（[#99](https://github.com/pawaca/dsh-edge/issues/99)）和 [LSP 导航](LSP-Navigation-zh)（[#101](https://github.com/pawaca/dsh-edge/issues/101)）——将建立在现有容器之上，而不是新的运行时。
