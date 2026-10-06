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
 - **`dsh-file-reference@0.1.2-rc.1` 作为接缝原样运行；Edge 提供 provider。**`EdgeFileReferenceService`（`edge-file-reference.ts`）继承上游抽象服务，每次查询只做一次 Computer VFS 目录列举：裸片段列会话工作目录，末尾斜杠列其命名的目录。它拒绝越出工作目录的路径，除非片段以 `.` 开头否则隐藏点前缀条目，按精确/前缀/子串匹配排序且目录优先，并安装上游的 `FILE_REFERENCE_PROMPT` 段，让模型在声称查看过被提及文件前先读取它。
 - **`withWorkspaceFiles`**（`instance.ts` → `EdgeSessionStoreConfig`）在 agent turn 之外执行一次有界的 Computer VFS 读取，因为补全发生在 turn 存在之前，此时 `EdgeFileSystem` 没有绑定 VFS。目录选择器（0.11.0）复用同一访问器。
 - **`dsh-client-ui-reference`** 从排除名单移出，进入已审核的启动图，composer 的 `@` 选择器是上游 UI。

### 用户可见行为

 - 在 composer 中输入 `@` 列出工作区条目；输入 `dir/` 下钻一层（每次按键一次 VFS 调用，没有递归索引）。
 - `@` 也列出其他会话，可按标题过滤；被提及会话的快照作为不可信上下文附加到模型请求。
 - 工作目录之外的路径（`@../`）不产生候选。

### 说明
 - Agent 作用域的 Remote（`fileReferences/list`、`sessionReferenceResolver/candidates`，与此前的 `commands/*` 相同）通过上游 `SessionController` 唤起冷会话并常驻至 Durable Object 回收；turn 仍按每轮开启一个 agent。
 - Edge 的排序器无法复用上游评分：它是 `dsh-file-reference-local` 中绑定 `node:fs` 的 `WorkspaceFileSearch` 的私有实现。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| `SessionReferenceResolver` | 复用 | 一行 `ctx.plugin()` 调用 + TYPERT 注册 |
| `FileReferenceService` 接缝 | 复用 | — |
| `EdgeFileReferenceService` | 桥接 | Computer VFS provider（`edge-file-reference.ts`） |
| `withWorkspaceFiles` 访问器 | 桥接 | turn 之外的 VFS 访问 |
| `dsh-client-ui-reference` | 复用 | 在 Web 装配中取消排除 |

## 历史

0.11.0 之前两个宿主包均未安装；所谓"已挂载"的客户端贡献只是 `dsh-api-remotes` 里生成的 Remote client，composer UI 本身被装配明确排除。
