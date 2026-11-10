# 交付物
一轮对话交给用户的东西：模型用 `present` 声明的文件，以及这一轮改动过的文件。Edge 带上了网页面板、`present` 工具（自 0.22.0 起），以及自 0.32.0 起针对文件工具编辑的变更文件卡片。

历史上游参考（0.2.1-rc.4）：[交付物文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/deliverables.md)

## 上游提供了什么

交付物包组包含两个 Host 部分和一个网页面板：

  - **`present` 工具**（`@deepseek-ai/dsh-tool-present`）— 模型声明已完成的文件（`PresentedFile`：路径和可选说明）。声明记录在一个仅写日志的会话事件中，文件留在原路径。
  - **工作区改动**（`@deepseek-ai/dsh-workspace-changes`，`ctx.workspaceChanges`）— 每轮结束后汇总这一轮改动过的文件（`WorkspaceChangesSummary`），并可按需给出单个文件的统一 diff（`WorkspaceFileDiff`）。上游通过 git 工作树快照和文件工具的写入来生成。
  - **交付物面板**（`@deepseek-ai/dsh-client-ui-deliverables`）— 在对话中展示两者：声明的文件，以及每轮的改动文件卡片和 diff。

## 当前 Edge 状态

⚠️ 部分提供：仅文件工具编辑。

| 部分 | Edge |
|---|---|
| 交付物面板 | 已包含在网页客户端中（0.19.0）。自 0.22.0 起显示通过 present 声明的文件，自 0.32.0 起显示改动过的文件。每张卡片都可在侧边栏预览。自 0.32.0 起（[#391](https://github.com/pawaca/dsh-edge/pull/391)），该包的 Host 部分原样挂载，所在的只读 `sandboxPolicy` 作用域与文件读取控制器相同。它提供 `/api/present.*` 和 `/api/changes.*`，取代 Edge 自己的 present 处理器。没有桌面时，它对 `GET /api/present.host` 回答 `available: false`，并在读取事件之前以 409 拒绝 `POST /api/present.open`，与之前一致。它还在系统提示中加入上游的 `ui:deliverable-file-references` 段落：把每个已有文件链接到其路径，主要结果在回复中直接展示，卡片有帮助时使用 `present`。 |
| `present` 工具 | 自 0.22.0 起原样挂载（[#282](https://github.com/pawaca/dsh-edge/pull/282)）：对会话文件系统能读取到的文件记录一条 `deliverables/presented` 事件。 |
| 工作区改动 | 自 0.32.0 起为**替换件**（[#391](https://github.com/pawaca/dsh-edge/pull/391)）：`EdgeWorkspaceChanges`（`edge-workspace-changes.ts`）按上游文档中的无 git 模式提供 `ctx.workspaceChanges`，因为 Worker 不运行 git。shell 和 Linux 容器中的编辑不会列出（见下文）。 |

### **替换件** 来自文件工具编辑的变更文件（0.32.0）
记录器挂在与上游相同的接口上：`tools/pre-execute` 把一次工具调用绑定到其会话的记录器，`fs/write-intent` 和 `fs/edit-intent` 在本轮第一次编辑前捕获 `write` 或 `edit` 的目标。每个捕获的路径会在 `agent/turn-stopping` 时（或工具结果较晚落定时在 `turn/end`）再次捕获、比较，并以 `workspace/changes {turn}` 事件公布；`/api/changes.summary` 和 `/api/changes.diff` 提供摘要和逐文件对比。

记录范围与比较方式：
- **范围：**只记录顶层会话，子代理不记录。`run_code`（PTC 模式）中的文件工具调用同样覆盖。
- **比较：**与上游一致，三行上下文，超过 100 ms 的比较按整份替换显示。前 8,000 字节内含 NUL 字节的文件视为二进制，超过 2 MiB 的文件视为过大。内容未变的重写不列出，只差结尾换行的文件按未变比较。
- **行数上限：**与上游不同，任一侧超过 20,000 行也视为过大，因为比较按行分配内存：一百万个短行的峰值达 265 MiB 堆内存，超过 Durable Object 的 128 MiB。
- **路径：**`path` 在工作目录内为相对路径，在其外为绝对路径；工作目录之外的 `/tmp` 不列出。

副本与保留：
- **副本位置：**存入 VFS 的 `/.dsh/workspace-changes/<会话>/<sha1>`，而不是宿主机临时目录，因此一个回合在内存中最多同时保留两份文件内容。
- **回收：**副本让其 blob 保持被引用，所以 VFS 内容回收（见[文件系统](Filesystem-zh)）不会动它们。
- **清理：**已释放会话的副本会删除，上一次激活的副本在下一次捕获前删除。
- **保留期限：**摘要随常驻会话保留，与上游随 Session 保留一致。
- **代价：**一个 `write` 新建一个文件的回合多写 31 行；没有文件工具编辑的回合写入的行数与之前相同。

尚未覆盖：只通过 `bash` 或在 Linux 容器中改动的文件。这需要回合开始时的 VFS 视图，即它的 `rev` 计数器加上每个改动文件在回合开始时的内容，而这是文件工具意图钩子给不了的。
