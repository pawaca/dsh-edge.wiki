# 会话引用
上游跨会话与文件引用系统——自 0.11.0 起在 Edge 中实现。

上游参考：[会话引用文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session-reference)

## 上游提供了什么
会话引用提供两个能力：

 - **文件引用**（`dsh-file-reference`）— 抽象的 `FileReferenceService` 接缝，在 agent 工作目录内做可取消的文件发现，返回仅含路径的补全候选。驱动 composer 中的 `@file` 提及语法。上游唯一的提供者 `dsh-file-reference-local` 用 `node:fs` 遍历本机文件系统建立模糊索引。
 - **会话引用**（`dsh-session-reference`）— 通过结构化 `@session` 提及实现跨会话上下文。`SessionReferenceResolver` 列出按工作目录亲和度排序的候选，在 `agent/pre-step` 监听器中改写规范的 `@[label](dsh-session:…)` 提及，并把被引用会话的快照作为不可信上下文附加。

两个服务都暴露 Typert Remote 方法（`fileReferences/list`、`sessionReferenceResolver/candidates`），客户端通过 `ctx.remote` 访问。

## Edge 状态

### 已在 0.11.0 实现
[#138](https://github.com/pawaca/dsh-edge/pull/138)（关闭 [#93](https://github.com/pawaca/dsh-edge/issues/93)）：

 - **`dsh-session-reference@0.1.2-rc.1` 原样运行。**它只 inject `sessionQuery`，`EdgeSessionQuery` 已经提供。其 TYPERT face 已注册，网关可路由 `sessionReferenceResolver/candidates`。
 - **`dsh-file-reference@0.1.2-rc.1` 作为接缝原样运行；Edge 提供 provider。**`EdgeFileReferenceService`（`edge-file-reference.ts`）继承上游抽象服务，在 0.30.0 之前每次查询只做一次 Computer VFS 目录列举（见下文“递归补全”）：裸片段列会话工作目录，末尾斜杠列其命名的目录。它拒绝越出工作目录的路径，除非片段以 `.` 开头否则隐藏点前缀条目，按精确/前缀/子串匹配排序且目录优先，并安装上游的 `FILE_REFERENCE_PROMPT` 段，让模型在声称查看过被提及文件前先读取它。
 - **`withWorkspaceFiles`**（`instance.ts` → `EdgeSessionStoreConfig`）在 agent turn 之外执行一次有界的 Computer VFS 读取，因为补全发生在 turn 存在之前，此时 `EdgeFileSystem` 没有绑定 VFS。目录选择器（0.11.0）复用同一访问器。
 - **`dsh-client-ui-reference`** 从排除名单移出，进入已审核的启动图，composer 的 `@` 选择器是上游 UI。

### 递归补全（0.30.0）
自 0.30.0 起（[#380](https://github.com/pawaca/dsh-edge/pull/380)，关闭 [#353](https://github.com/pawaca/dsh-edge/issues/353)），`EdgeFileReferenceService` 在 Computer VFS 上遵循上游本地 provider（`dsh-file-reference-local`）的做法：

 - **裸片段。** 不含 `/` 的片段在工作目录的递归索引上做模糊排序：先是名称的精确、前缀和子串匹配，再是路径子串和按顺序的子序列，所以 `rdm` 能找到 `docs/README.md`。隐藏名称下的路径会被跳过，除非查询本身指向它。
 - **目录查询。** 含 `/` 的查询仍只列出那一个目录，可以相对于工作目录，0.30.0 起也可以是工作目录内的绝对路径。它总是实时读取目录。
 - **排除的目录。** 索引跳过上游排除的名称：`.git`、`node_modules`、`dist`、`build`、`out`、`coverage`、`target`、`.next`、`.nuxt`、`.turbo`、`.venv`、`__pycache__`、`.pytest_cache`、`.mypy_cache`、`.gradle`。
 - **上限。** 每个索引最多 10,000 个条目（上游为 50,000）和 1,000,000 个路径字符，因为每次目录列举都要读取 Durable Object 行。同一工作目录下的会话共享一个索引，最多保留 4 个工作目录的索引（最久未查询的先丢弃），同一时间只读取一个索引。
 - **过期。** 与上游一样，索引只在出现工具结果后过期，任何会话的工具结果都算，因为所有会话共享一个工作区；下一次裸查询先用旧索引回答，同时读取新索引。因此上传的文件或通过 owner API 写入的文件，要等下一次工具调用之后才能被裸查询找到。

只有工作目录中的第一次裸查询需要等待索引，每个条目约读取 3.5 行；之后的查询约读取 2 行。在 200 个条目的目录树上，第一次裸查询读取 741 行，之后每次 2 行（0.29.0 为 15 行）。

### 用户可见行为

 - 在 composer 中输入 `@` 列出工作区条目；输入 `dir/` 下钻一层。0.30.0 起裸片段会搜索整个工作目录（见上文）；0.11.0 到 0.29 只列出工作目录本身。
 - `@` 也列出其他会话，可按标题过滤；被提及会话的快照作为不可信上下文附加到模型请求。
 - 工作目录之外的路径（`@../`）不产生候选。

### 说明
 - Agent 作用域的 Remote（`fileReferences/list`、`sessionReferenceResolver/candidates`，与此前的 `commands/*` 相同）通过上游 `SessionController` 唤起冷会话并常驻至 Durable Object 回收；turn 仍按每轮开启一个 agent。
 - Edge 的排序器无法直接导入上游评分：它是 `dsh-file-reference-local` 中绑定 `node:fs` 的 `WorkspaceFileSearch` 的私有实现。0.30.0 起 Edge 改为移植它的排序和排除规则。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| `SessionReferenceResolver` | 复用 | 一行 `ctx.plugin()` 调用 + TYPERT 注册 |
| `FileReferenceService` 接缝 | 复用 | — |
| `EdgeFileReferenceService` | 桥接 | Computer VFS provider（`edge-file-reference.ts`）；0.30.0 起使用递归索引 |
| `withWorkspaceFiles` 访问器 | 桥接 | turn 之外的 VFS 访问 |
| `dsh-client-ui-reference` | 复用 | 在 Web 装配中取消排除 |

## 历史

0.11.0 之前两个宿主包均未安装；所谓"已挂载"的客户端贡献只是 `dsh-api-remotes` 里生成的 Remote client，composer UI 本身被装配明确排除。
