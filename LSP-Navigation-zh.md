# LSP 导航
未实现（[#101](https://github.com/pawaca/dsh-edge/issues/101)）——上游的语义代码导航在 Edge 中不可用。自 0.18.0 起，Linux 容器为剩余工作提供了宿主。

上游参考：[LSP 导航](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/lsp)

## 上游提供了什么

LSP 接缝是一个可选的能力层，通过 `ctx.lsp` 暴露语义代码导航。分布在三个包中：

  - **dsh-lsp** — 服务定义：`LspService`，提供 provider 注册和查询分发
  - **dsh-lsp-stdio** — stdio 宿主：通过 `node:child_process` 启动语言服务器进程（TypeScript、Python、Go 等）
  - **dsh-tool-lsp** — 工具消费者：注册模型可用的四个语义查询工具

四个操作组成封闭联合：**goToDefinition**、**findReferences**、**goToImplementation**、**hover**。每个 provider 注册稳定的 ID 和扩展名到语言的映射。该服务可选，不在 agent loop 核心执行路径上。

## 当前 Edge 状态

未实现 三个 LSP 包均不在 Edge 的依赖中。没有 `ctx.lsp` 服务。模型无法执行跳转定义、查找引用或悬浮查询。

主要阻塞是 stdio 宿主（`dsh-lsp-stdio`）：它通过 `node:child_process` 启动长期运行的语言服务器进程，这在 Cloudflare Workers 中不可用。Container 部署（0.18.0）可以运行原生程序，但只能作为运行到结束的 bash 命令（见 [子进程](Subprocess-zh)）；目前还没有机制让语言服务器在容器中常驻，或把它的 stdio 桥接到 Durable Object。

## Cloudflare 启用路径

| 方案 | 能力 | 所需 Plan | 复杂度 |
|---|---|---|---|
| Cloudflare Containers | 完整 LSP——在 Linux 容器中运行真正的语言服务器（tsserver、pylsp、gopls）。容器自 0.18.0 起已存在（"+ Work on code projects"），带 node 22 和 python3，工作区已挂载到 `/workspace`。 | Workers Paid | 高——需要常驻的语言服务器宿主、stdio 桥接，并与空闲休眠共存（容器和工作区挂载已就绪） |
| Tree-sitter WASM | 部分——符号提取、常见语言的跳转定义。无悬浮文档，跨文件引用有限。在 Workers 中运行，无需容器。 | 免费 plan 兼容 | 中——实现基于 Tree-sitter WASM 解析器的 `LspProvider` |

**容器方案**：`ContainerLspProvider` 实现上游 `LspProvider` 接口，在现有的 Linux 容器内启动语言服务器，而非通过本地 stdio。两部分已经具备：容器生命周期（由实例 DO 按需启动，空闲 5、10 或 30 分钟后休眠）和工作区访问（文件保留在 DO 中，`computerd` 将其挂载到 `/workspace`）。缺少的是语言服务器宿主：容器内的常驻进程，其 stdio 桥接到 DO；它需要在使用期间保持容器唤醒，并适应容器 2 条命令的并发上限。

**Tree-sitter 方案**：适用于免费 plan 的轻量替代。Tree-sitter WASM 解析器可以提取符号、在文件或项目内导航定义、提供基本的结构信息。无法达到完整 LSP 的精度（无类型推断、无语言服务器的悬浮文档），但能覆盖最常见的导航需求。

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| LspService (dsh-lsp) | 缺失 | 服务定义——无平台依赖，可直接安装 |
| Stdio 宿主 (dsh-lsp-stdio) | 缺失 | 需要 node:child_process——需要在 Linux 容器（0.18.0）中实现语言服务器宿主 |
| 工具消费者 (dsh-tool-lsp) | 缺失 | 无平台依赖——服务就绪后可直接安装 |

> **关键观察**：服务定义和工具消费者包没有平台依赖——可以直接安装。只有 stdio 宿主需要平台相关的替换（Container 或 Tree-sitter 方案）。上游的 `LspProvider` 接口是正确的扩展点。

## TODO

> **构建 Container 支撑的 LSP provider。**容器自 0.18.0 起已存在，并已在 `/workspace` 看到工作区。待解决的问题：容器唤醒（约 5 秒）加上服务器预热后 tsserver/pylsp 的启动延迟；语言服务器经挂载工作区访问文件的性能；常驻服务器如何与空闲休眠窗口和 2 条命令并发上限相处。

> **评估 Tree-sitter WASM 作为免费 plan 替代。**哪些语言有成熟的 Tree-sitter WASM 解析器？仅用 Tree-sitter 查询能否实现跨文件的跳转定义和查找引用？包含 WASM 解析器对 bundle 大小的影响？
