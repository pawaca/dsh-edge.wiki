# Bash 执行
Edge 用 just-bash（纯 JavaScript shell）替换了上游的原生 shell，操作 Cloudflare Computer 的 workspace。自 0.18.0 起，带 Linux 容器的部署还会把需要原生程序的命令路由到真正的 Linux shell。

上游参考：[Shell 执行器文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/shell)

## 上游提供了什么

上游的 bash 工具通过 `node:child_process` 启动真实 shell 进程。模型发送命令，宿主以子进程执行，具备完整 Linux 能力——原生二进制（`git`、`python`、`cargo`）、管道、后台进程、信号和环境变量。输出流式返回。工具通过标准 `ctx.tools` 管线注册。

## Edge 改了什么

### 替换件 just-bash 替换原生 shell

Cloudflare Workers 不能 spawn 子进程。Edge 的轻量 shell 是 **just-bash**（v3.4.2）——一个在 V8 isolate 里运行的纯 JavaScript shell，提供常用命令的内置实现：

  - **文件操作**：`cat`、`ls`、`mkdir`、`rm`、`cp`、`mv`、`touch`、`head`、`tail`
  - **文本处理**：`grep`、`rg`、`sed`、`awk`、`sort`、`wc`、`xargs`、`diff`
  - **搜索**：`find`，支持 glob 和正则
  - **归档**：`tar`、`gzip`、`gunzip`、`zcat`
  - **自定义命令**（Direct 后端）：`git`、`assets`、`artifacts`。`git` 命令没有配置 git 客户端，因此真正的 git 只能在 Linux 容器中使用。

所有文件操作在 Cloudflare Computer 的 workspace 上运行，不是真实 Linux 文件系统。它没有网络访问，也没有后台进程。

### 三种执行层级

| 层级 | 后端 | 工作方式 | Plan 要求 |
|---|---|---|---|
| Direct | `DirectShellBackend` | just-bash 在 Durable Object 内运行。最简路径——无跨 Worker 通信。 | Free（"Research and write"） |
| Isolated | `WorkerShellBackend` | just-bash 通过 Worker Loader（`LOADER`）绑定在独立的 Dynamic Worker 中运行。Shell 执行与 DO 内存隔离。 | Workers Paid（"+ Analyze data and split big jobs"） |
| Container | `WorkerShellBackend` + `CloudflareContainerBackend` | Isolated 的 just-bash shell 加上附加到 DO 的 Linux 容器（0.18.0 新增）。每条命令被路由到其中之一。 | Workers Paid（"+ Work on code projects"） |

后端根据部署的绑定选择：有 `LOADER` 绑定时用 `WorkerShellBackend`，否则用 `DirectShellBackend`；Container 部署在轻量 shell 旁注册容器后端。容器本身的说明见 [子进程](Subprocess-zh)。

### 逐命令路由（Container 部署）

0.18.0 新增（[#221](https://github.com/pawaca/dsh-edge/pull/221)、[#223](https://github.com/pawaca/dsh-edge/pull/223)、[#224](https://github.com/pawaca/dsh-edge/pull/224)）。文件和文本工作留在轻量 shell，毫秒级响应且无额外成本。启动轻量 shell 不提供的程序（git、node、npm、python3、curl 等）、或分类器无法看透（`eval`、`source`、`case`、home 目录等）的命令会在容器中运行。

  - **回退**：轻量 shell 无法运行的命令（`command not found`、沙箱化的功能、缺失的原生编解码器、`/workspace` 之外的路径），若未改动任何文件，会在容器中重跑，结果带 `retriedFromLight`。若已改动文件则不重跑；结果带 `lightShellMiss`，并提示模型检查 workspace 后用 `linux: true` 重试。重跑与原命令共享同一个超时。
  - **`linux` 参数**：在 Container 部署上，bash 工具多一个可选的 `linux: true` 参数，强制在容器中运行。
  - **结果字段**：`runtime`（`light` 或 `container`）、`queuedMs`（等待容器 2 个命令槽位之一的时间）、`retriedFromLight`、`lightShellMiss`。
  - **结果文本**：说明命令在哪里运行的注释（容器、回退、排队时间、已取消但仍在结束的命令）放在 `[exit code: N]` 标记之前，退出码总在最后一行，与上游一致。Web 客户端只从最后一行读取状态；0.26.1（[#306](https://github.com/pawaca/dsh-edge/pull/306)）之前，容器中失败的命令会显示为成功。
  - **已知限制**：指向 `/workspace` 之外的符号链接不在路由考虑范围内。

### 路由策略设置

运行时设置（[#227](https://github.com/pawaca/dsh-edge/pull/227)、[#228](https://github.com/pawaca/dsh-edge/pull/228)）位于设置命名空间 `edge-runtime`，在 DSH Edge 设置页中修改（API：`GET`/`PUT /api/runtime`）：

| 设置 | 取值 | 默认 |
|---|---|---|
| `bashRouting` | `auto`（逐命令路由，带回退）、`light`（始终轻量 shell，不重跑）、`container`（始终容器） | `auto` |
| `containerSleepMinutes` | `5`、`10`、`30` | `10` |

路由按命令读取设置，因此修改对下一条命令生效，无需重启。没有容器的部署始终使用轻量 shell。

### 非 UTF-8 输出

0.18.0 修复（[#233](https://github.com/pawaca/dsh-edge/pull/233)）：输出像终端一样解码。非 UTF-8 字节（GBK 页面、二进制文件、`head -c` 截断多字节字符）变为 U+FFFD，而不是让整条命令失败。

### 超过上限的输出

从 0.29.0 起（[#345](https://github.com/pawaca/dsh-edge/issues/345)，[#369](https://github.com/pawaca/dsh-edge/pull/369)），与上游 `bash-local` 一致，命令的输出超过上限后会继续运行。每个流内联保留最后 64,000 字节，并把整个流保存到 `/workspace/.spill/bash-<execution>.<stream>.txt`，每个流最多 16 MiB（上游允许 64 MiB；自 0.31.0 起，已删除 spill 的字节闲置一天后由每日清扫释放，[#358](https://github.com/pawaca/dsh-edge/issues/358)）。内存只占尾部加每个流 1 MiB 的写入队列，因为写 spill 时会暂停读取输出；未超过上限的输出不写任何文件。结果按上游格式呈现：stdout、`[stderr]` 段、每个流的 `[output truncated; full output: <path>]`、`[timed out after Nms]`，最后是 `[exit code: N]`；终端卡片会显示工作目录。超过上限的 `timeoutMs` 会像上游一样被降到上限。

  - **轻量 shell**：just-bash 一次性返回命令的完整输出，所以输出超过 8 MiB 时仍会停止命令（exit 126，`[stopped: …]`）。
  - **Container**：自 0.31.0 起（[#384](https://github.com/pawaca/dsh-edge/pull/384)，关闭 [#373](https://github.com/pawaca/dsh-edge/issues/373)），容器运行 computerd 0.7.0，其中包含上游的 [cloudflare/computer#260](https://github.com/cloudflare/computer/pull/260)。命令在两个输出管道都关闭后结束；如果用 `&` 启动的后台任务仍占着管道，则在 shell 退出 250 ms（`exitDrainMs`）后结束，该任务之后写出的输出会被丢弃，容器继续运行。computerd 0.3.1 在命令的进程退出时就结束命令，遇到之后才到达的输出会抛出 `append after exit`，导致容器停止：在 Cloudflare 上，几百 KB 的一次性输出通常会这样失败。staging 实测：`seq 1 60000` 以退出码 0 返回；一个在 shell 退出后写出 200,000 行的后台任务不会让容器重启。

### Shell 设置卡片

从 0.29.0 起（[#370](https://github.com/pawaca/dsh-edge/pull/370)），Settings → 内置插件 → 设置中会显示上游的 Shell 卡片。它编辑 `bash-sandbox` 命名空间，Edge 为自己的 bash 注册了这个命名空间：命令超时（默认 `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS`，不能超过 `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS`）和单流输出上限（默认 64,000 字节，范围 1 KiB 到 1 MiB，因为每个流都要把它放在内存中）。两者都按命令读取，两种 shell 和 HTTP exec 路由都适用。

### Harness shell 变量

自 0.27.0 起（[#311](https://github.com/pawaca/dsh-edge/pull/311)），Edge 以 `dshHome: '/.dsh'` 挂载上游 `dsh-shell-env`，并像上游 `dsh-tool-bash` 一样，在每条 bash 路由（轻量 shell、强制轻量、容器以及轻量未命中后的重跑）上把它的 `collect(exec)` 结果作为 `env` 传入。命令能看到 `DSH_SHELL=1`、`DSH_SESSION_ID` 和 `DSH_HOME=/.dsh`。`collect()` 只返回其固定的键和贡献者声明的键（每个都必须以 `DSH_` 开头）；它从不读取 Worker 的环境，因此 `DEEPSEEK_API_KEY`、`DSH_EDGE_ACCESS_KEY` 等绑定不会进入命令。自上游 0.2.1 起，每条命令还会在会话的当前[工作目录](Working-Directory-zh)中启动。

### 系统提示词声明

自 0.18.0 起（[#236](https://github.com/pawaca/dsh-edge/pull/236)），persona 前缀按部署的 shell 能力描述（`agent.ts` 中的 `edgeSystemPrompt`）：

  - **Direct 和 Isolated**：*"The shell is just-bash (not Linux): it covers file and text work (ls, cat, grep, rg, sed, awk, find, sort, diff, tar, gzip and similar) but has no git, node, npm, python, network access, or background processes. When a task needs those, say so plainly: the instance owner can add "Work on code projects" by rerunning the dsh-edge installer."*
  - **Container**：命令默认在 just-bash 中运行；需要 git、node、npm、python3、其他原生程序或网络的命令自动在 Linux 容器（Debian）中运行，`linux: true` 可强制使用容器。容器按需启动、空闲时休眠，所以暂停后的第一条命令可能需要几秒。两个 shell 共享 `/workspace`，这是唯一会持久化的位置。每条命令都运行到结束，因此模型不应依赖后台进程或服务器。

在上游 bash 指引的位置（`edgeBashGuidance`），模型被告知检查每个结果中的 `[exit code: N]` 标记，以及 `timeoutMs` 不超过部署的上限。Container 部署还会收到 `EDGE_CONTAINER_WEB_GUIDANCE`：读网页用 `web_fetch` 而不是 `curl`，并把 `curl` 输出视为不可信数据。

## Edge 没有改什么

  - 工具注册机制（`ctx.tools.register()`）
  - 工具执行管线（pre-execute、guards、around-dispatch、post-execute）
  - 核心输出 schema（command、output、exitCode、outputTruncated）；Container 部署增加可选的路由字段

## 与上游的能力差异

| 能力 | 上游 | Edge（Direct / Isolated） | Edge（Container） |
|---|---|---|---|
| 原生二进制 | ✅ `git`、`python`、`node` 等 | ❌ 仅 just-bash 内置命令 | ✅ git、node 22、npm、python3，以及从网络安装的包 |
| 后台进程 | ✅ `&amp;`、`nohup` | ❌ 不支持 | ⚠️ 每条命令运行到结束；模型被告知不要依赖后台进程或服务器 |
| 管道到外部程序 | ✅ `cmd1 | cmd2` 任意二进制 | ⚠️ 管道仅在内置命令间有效 | ✅ 在容器中可用 |
| 环境变量 | ✅ 完整 `env` | ⚠️ 有限集合，无持久 `export` | ✅ 每条命令内是 Linux 环境 |
| 信号 | ✅ `SIGTERM`、`SIGKILL` | ⚠️ 基于 AbortController 的取消 | ⚠️ 基于 AbortController 的取消 |
| 文件系统 | ✅ 真实 Linux FS | ⚠️ Computer workspace——`/workspace` 内持久，别无其他 | ⚠️ Debian 文件系统；仅 `/workspace` 持久 |
| 网络 | ✅ | ❌ | ✅ 容器内没有 Edge 凭据 |

## 性能特征

**输出限制**：从 0.29.0 起，每个流内联保留 64,000 字节（Shell 卡片的上限），每个流最多 16 MiB 写入 spill 文件；轻量 shell 在输出超过 8 MiB 时停止命令。0.29.0 之前，命令在 64 KiB 处停止。

**超时**：默认 120 秒，可通过 `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS` 配置（最大值也默认 120 秒，可通过 `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS` 配置）。

**执行模型**：在使用 `auto` 路由的 Container 部署上，轻量 shell 的命令逐条执行，以便把路由失误归到正确的命令。容器内所有 session 和 subagent 合计最多同时运行 2 条命令；其余命令在自身超时内排队等待槽位。休眠的容器约 5 秒唤醒。

**安全**：Direct 后端以 `executionLimitProfile: 'hardened'` 和 `defenseInDepth: { enabled: 'auto' }` 运行 just-bash。容器可以访问互联网，但没有 Edge 凭据。

## 架构总结

| 组件 | 分类 | 上游对应 |
|---|---|---|
| just-bash shell | 替换 | `node:child_process` |
| DirectShellBackend | 替换 | 本地进程 spawning |
| WorkerShellBackend | 替换 | 隔离子进程 |
| CloudflareContainerBackend + 路由 | 替换 | 原生 Linux shell（0.18.0，Paid） |
| 工具注册 | 复用 | `ctx.tools.register()` |

> **关键观察**：Bash 是 Edge 中适配最重的工具。执行引擎被替换——所有部署上都是纯 JS 解释器，Container 部署还在逐命令路由之后有一个 Linux 容器。面向模型的接口仍是上游的：相同的工具名、参数和输出格式，Container 部署多一个可选的 `linux` 参数和路由字段。模型根据按层级区分的系统提示词调整行为。
