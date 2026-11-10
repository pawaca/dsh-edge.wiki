# 文件系统

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 新增 `patchText`、`deleteFile`、`moveFile` 提供方方法和删除跟踪；patch/move 文本限制为 2 MiB。`apply_patch` 工具仍关闭，`fs-observation-policy` 继续开启，与上游默认不同。这些是提供方接口，不代表新增模型工具已启用。

上游文件操作子系统在 Edge 中的适配。

上游参考：[文件系统](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/filesystem)

## 上游提供了什么

文件系统子系统通过四个包为模型提供安全的、有保护的文件操作：

  - **dsh-fs** — 抽象 `FileSystem` 服务（`ctx.fs`），定义 `resolve`、`stat`、`lstat`、`readText`、`streamText`、`readBytes`、`readByteRange`、`writeText`、`editText`、`listDir`。
  - **dsh-fs-local** — 使用 `node:fs` 的本地磁盘后端。
  - **dsh-tool-fs** — 注册四个模型工具：`read`、`write`、`edit`、`read_image`。
  - **dsh-sandbox** — 强制可写根目录策略和路径规范化。

写入保护（`createIfAbsent`、`replaceIfVersion`）防止过时覆盖。编辑是原子的字面替换，带匹配验证。错误码（`FS_STALE_VERSION`、`FS_NOT_FOUND`、`FS_IO_ERROR` 等）稳定且可编程。

## Edge 改了什么

### 替换件 EdgeFileSystem → Cloudflare Computer VFS

`EdgeFileSystem`（526 行）继承上游抽象 `FileSystem` 类。每个方法委托给 Cloudflare Computer VFS API。关键适配：

  - **AsyncLocalStorage** 提供 turn 作用域的 VFS 绑定——每个活跃 turn 通过 `runInScope()` 获得自己的 `{vfs, cwd}`，同一 DO 上的并发 session 不会交叉污染。
  - **readText 在读取后调用 stat** 获取真实的 `mtime:size` 版本令牌，匹配上游的新鲜度保护契约。
  - **streamText 使用真实的分块流式传输** — `openReadStream()` 从 VFS 字节流获取 `ReadableStreamDefaultReader`，通过 `TextDecoder('utf-8', { fatal: true })` 分块解码，归一化 `\r\n` / `\r` 行尾，逐块 yield 文本。NUL 字节触发 `FS_NOT_TEXT`。挂起 CR 状态机正确处理切分 `\r\n` 对的块边界。读取失败时关闭 reader 并保留错误，确保原始错误不被清理失败掩盖。
  - **readBytes 和 readByteRange** 从 VFS 字节流读取原始二进制。`readBytes` 强制 `maxBytes` 上限，超出时以 `FS_TOO_LARGE` 拒绝。`readByteRange` 跳过 `offset` 字节前缀后收集最多 `length` 字节——供 workspace-files 控制器用于有界文件预览。
  - **writeText 创建父目录**——写入前通过 `vfs.mkdir(parentDir, { recursive: true })`，因为 VFS 路径可能不存在。
  - **stat/lstat 对 ENOENT 返回 undefined**；其他错误传播为 `FS_IO_ERROR`。

### 上传文件（0.28.0）

自 0.28.0 起（[#356](https://github.com/pawaca/dsh-edge/pull/356)），上传文件存储在 VFS 的 `/.dsh/attachments/v1/files/<prefix>/<digest>/<name>`，上游 `dsh-client-file-upload` 以 `EdgeFileUploads` 挂载，取代原来的 `EdgeFileUploadsStub`（见[附件](Attachment-zh)）。`EdgeFileSystem` 为它们提供两个钩子：

  - **`processPathFromHostPath`** 原样返回已存储文件的路径，因此上游告诉模型的路径就是 `read` 和 `grep` 打开的路径。其他宿主路径没有进程可见的形式。
  - **只读保护。** `writeText` 和 `editText` 以 `FS_PERMISSION_DENIED` 拒绝 `/.dsh/attachments` 下的任何路径，模型需要先把文件复制到别处再修改。轻量 shell 绕过该提供者，仍可以改动这些文件；之后存储在读取时的长度和摘要校验（`ATTACHMENT_CORRUPT`）会发现被改动的副本，例如在会话日志下载中。

### 直接复用 ToolFs

`dsh-tool-fs` 原封安装。四个模型工具使用 `ctx.fs`（解析为 `EdgeFileSystem`）。工具 schema、保护逻辑、diff 输出格式和行号显示都是上游代码。

### dsh-sandbox（无补丁）

早期版本曾为 `dsh-sandbox` 打补丁，移除其 `node:fs` 和 `node:os` 导入。该补丁已在 [#125](https://github.com/pawaca/dsh-edge/pull/125) 中移除：现在这个包原样加载，没有安装 `ctx.sandbox` 服务，`EdgeFileSystem` 也从不调用 `canonicalPath()` 或 `writableRoots()`。见 [沙箱](Sandbox-zh)。

### 直接复用 观察策略（0.20.0）

自 0.20.0 起（[#263](https://github.com/pawaca/dsh-edge/pull/263)），Edge 原样挂载上游 `dsh-fs-observation-policy`。`edit`，以及用 `write` 覆盖已有文件，在本会话读过该文件之前会被拒绝；文件在读取之后被改动过（例如通过 `bash` 或 Linux 容器）时，会因已过期被拒绝。`EdgeFileSystem` 提供该策略要求的保护：对同一文件的写入或编辑在按目标加的锁下逐个执行，与上游 `LocalFileSystem` 一致，并会等到比文件 mtime 更晚的毫秒再写入，所以同一毫秒内两次同样大小的写入仍会得到不同的版本。shell 和容器的写入不经过这把锁，与上游一致；在受保护写入之前完成的改动会被发现，发生在其间的不会。

### 替换件 glob 和 grep（0.21.0）

上游的 `dsh-tool-fs-search` 需要通过 `ctx.subprocess` 运行 ripgrep 程序。`src/edge-fs-search.ts`（[#270](https://github.com/pawaca/dsh-edge/pull/270)）保留它的工具契约，在 VFS 上执行搜索（见[工具](Tools-zh)）：

  - **遍历。** 每个目录一次 `readdir`，同时返回每个文件的大小和 mtime，所以 `glob` 能像 ripgrep 的 `--sort=modified` 那样最旧的在前，而不必对每个文件 `stat`。跳过版本控制目录（`.git` 及上游排除的其他目录）；`grep` 还会像 ripgrep 一样跳过隐藏条目。
  - **Ignore 文件（0.29.0）。** 从 [#366](https://github.com/pawaca/dsh-edge/pull/366) 起，`grep` 按 ripgrep 的优先级应用 `.rgignore`、`.ignore` 和（在 git 仓库内的）`.gitignore` 文件，且不进入被忽略的目录，所以一个很大的被忽略的 `node_modules` 只算一个条目。与 ripgrep 的 `--glob` 一致，被 `include` 匹配的文件即使被忽略或隐藏也会被搜索。`glob` 保持上游的 `--no-ignore --hidden`，会列出被忽略的文件。与 ripgrep 的差异作为已记录的限制保留：ignore glob 中的 `?` 和字符类按字符而不是按字节匹配；不读取全局 gitignore 文件和 `.git/info/exclude`；超过 256 KiB 的 ignore 文件不生效；一次搜索最多编译 5,000 个 ignore 匹配器（按遍历顺序计入），最多测试 5,000,000 次，超过后像遍历超过条目上限一样失败。
  - **Glob。** 用 `minimatch` 按 ripgrep 的规则匹配：不含 `/` 的模式匹配任意深度的文件名，不支持扩展 glob；ripgrep 15 拒绝的语法（未闭合的 `[` 或 `{`、反向范围、末尾悬空的 `\`）以 `SEARCH_INVALID_PATTERN` 失败。
  - **正则。** `re2js`，即 `just-bash` 已经打包的线性时间 RE2 引擎，所以病态正则不会卡住 Durable Object。
  - **上限。** 一次搜索最多列出 20,000 个条目；`grep` 以流的方式读文件，超过 4 MiB 或遇到 NUL 字节就停止，最多保留 20,000 行匹配或 20 MB 文本。所有上限都在执行过程中强制执行，并在每次列目录和每次读取前后检查是否已取消（30 秒的工具超时）。

### 补丁：冷缓存下的路径查找（0.21.0）

Computer 的 VFS 用一条递归 SQL 查询解析路径，并在内存中保留最多 8,192 个已解析的路径。在 `@cloudflare/computer` 0.3.1 以及 0.7.0 中，这条查询的连接顺序让 SQLite 只按父目录查找目录条目，所以缓存为空时（新启动或被回收的 Durable Object），路径的每一层都会读取该目录的全部条目。自 0.21.0 起（[#274](https://github.com/pawaca/dsh-edge/pull/274)），Edge 保留一处只改这条查询的补丁（`CROSS JOIN`），让查找使用完整的 `(parent_inode, name)` 键。冷缓存下，搜索 1,000 个文件的内容从读取 491,163 行降到 41,637 行，列出它们从 10,175 行降到 2,654 行；结果不变。当已发布的库不再需要这个补丁时，`tests/vfs-resolve-plan.spec.ts` 会失败。

## Edge 没有改什么

  - 工具定义和参数 schema（read/write/edit/read_image）
  - 写入保护语义（createIfAbsent、replaceIfVersion）
  - 编辑原子性和匹配验证
  - 错误码及其稳定分类
  - 观察策略事件（fs/write-intent、fs/edit-intent、fs/observed）

## 性能特征

### VFS I/O

所有文件操作通过 Cloudflare Computer 的 VFS，这是一个基于 SQLite 的虚拟文件系统，限定在 workspace 内。读写很快（没有传统意义上的磁盘 I/O），但受 DO 存储限制约束。大文件可能在触及上游 `FS_TOO_LARGE` 字节上限之前就碰到 VFS 存储限制。

### 删除的字节不会回收

`@cloudflare/computer` 从不删除内容 blob（`vfs_blobs` / `vfs_blob_bytes`），0.3.1 如此，0.7.0 仍然如此：被删除或被覆盖的文件失去块链接，但字节仍留在存储中。对一个 1 MiB 文件测得：删除后其块链接从 2 降到 0，blob 字节仍为 1,048,576。

自 0.31.0 起（[#386](https://github.com/pawaca/dsh-edge/pull/386)，关闭 [#358](https://github.com/pawaca/dsh-edge/issues/358)），Edge 在每日 spill 清扫中回收这些字节（`src/edge-vfs-reclaim.ts`）：
- **删除什么：**没有任何 `vfs_chunks` 行引用、且 `last_seen` 早于一天前的 blob。流式写入会先暂存块再建立链接，容器拉取也会先暂存内容再应用条目；每次暂存都会刷新 `last_seen`。
- **何时运行：**每次清扫处理一页；Linux 容器运行时跳过，因为拉取可能正处于找到 blob 与建立链接之间。
- **上限：**每页最多按 hash 顺序读取 1,000 个 blob、删除 200 个，下一次清扫从读到的最后一个 blob 之后继续。每次引用检查都是在覆盖索引 `vfs_chunks_by_hash` 上的一次定位，找到第一个引用即停止，因此每页最多读取约 2,000 行。
- **版本锁定：**只在 VFS 结构版本 10 上运行。`tests/edge-vfs-reclaim.spec.ts` 锁定了它对已安装 Computer 的假设（结构版本、Computer 自身从不删除 blob、每次写 blob 都刷新 `last_seen`、只有 `vfs_chunks` 引用 blob），Computer 升级若改变其中任何一点，CI 就会失败。
- **实测：**`tests/vfs-reclaim.probe.mjs` 在 Workers 运行时中运行它，Direct 和 Isolated 两种模式都测过。被删除文件的 938,890 字节被释放，保留的文件能完整读回。

Computer 0.7.0 还会在首次打开时把 VFS 结构版本从 8 升到 10（`vfs_changes.prior`、`_vfs_mounts.version`）。0.30 拒绝版本 10，因此从 0.31 回滚的实例无法读取其工作区。

### 流式 vs 缓冲读取

`streamText` 现在逐块 yield 从 VFS `ReadableStream` 到达的文本，而非先缓冲整个文件。这降低了大文本文件的峰值内存使用，并匹配上游契约的流式语义。UTF-8 解码器以流式模式（`{ stream: true }`）运行以处理跨块边界的多字节字符。行尾归一化通过单字符挂起状态处理块边界处的 `\r`。

### readByteRange 用于文件预览

workspace-files 控制器使用 `readByteRange` 在浏览器侧边栏中提供有界文件预览。实现跳过 `offset` 之前的字节而不缓冲它们，然后收集最多 `length` 字节。这避免了为预览渲染将整个大文件加载到内存中。

### AsyncLocalStorage 开销

`AsyncLocalStorage.run()` 是 V8 原生实现，每次调用开销极小——远低于 1 微秒。每个 turn 调用一次（在 `runInScope()` 中），不是每个文件操作都调用。turn 内部的 `getStore()` 是单次上下文查找。

### 并发 session 安全性

每个 turn 的 VFS 绑定通过 `AsyncLocalStorage` 限定作用域，共享同一 DO 的两个 session 可以并发执行文件操作而不交叉污染。此前使用全局 `activeBinding` 变量，在交错异步 turn 下导致错误 VFS 绑定——在 0.7.0-alpha.1 中替换。

### 版本令牌准确性

`readText` 在读取文件后调用 `vfs.stat()` 获取真实的 `mtime:size` 对。确保版本令牌匹配实际文件状态，防止后续编辑时出现误报 `FS_STALE_VERSION` 错误。额外的 stat 调用增加一次 VFS 往返。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| EdgeFileSystem | 替换 | 526 行——VFS 委托 + 流式传输 + AsyncLocalStorage |
| 上传文件钩子 | 扩展 | `processPathFromHostPath` 与 `/.dsh/attachments` 写入保护（0.28.0） |
| ToolFs (read/write/edit/read_image) | 复用 | 一行 `ctx.plugin()` 调用 |
| dsh-sandbox | 复用 | 自 #125 起不再打补丁；EdgeFileSystem 不调用它 |
| dsh-fs-observation-policy | 复用 | 一次 `ctx.plugin()` 调用；EdgeFileSystem 中按目标加写锁（0.20.0） |
| glob, grep | 替换 | `edge-fs-search.ts` 在 VFS 上执行（0.21.0） |
| @cloudflare/computer 路径查询 | 补丁 | 一条查询改为 `CROSS JOIN`（0.21.0） |

> **关键观察**：EdgeFileSystem 是教科书式的能力接缝替换——上游定义抽象 `FileSystem` 类，Edge 提供平台相关后端。0.15.0-alpha.1 升级带来了真实的分块流式传输（`streamText`）和二进制读取（`readBytes`、`readByteRange`），缩小了与上游契约的差距。工具层和保护逻辑完全运行上游代码。
