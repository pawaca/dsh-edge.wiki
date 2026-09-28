# 文件系统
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

`EdgeFileSystem`（386 行）继承上游抽象 `FileSystem` 类。每个方法委托给 Cloudflare Computer VFS API。关键适配：

  - **AsyncLocalStorage** 提供 turn 作用域的 VFS 绑定——每个活跃 turn 通过 `runInScope()` 获得自己的 `{vfs, cwd}`，同一 DO 上的并发 session 不会交叉污染。
  - **readText 在读取后调用 stat** 获取真实的 `mtime:size` 版本令牌，匹配上游的新鲜度保护契约。
  - **streamText 使用真实的分块流式传输** — `openReadStream()` 从 VFS 字节流获取 `ReadableStreamDefaultReader`，通过 `TextDecoder('utf-8', { fatal: true })` 分块解码，归一化 `\r\n` / `\r` 行尾，逐块 yield 文本。NUL 字节触发 `FS_NOT_TEXT`。挂起 CR 状态机正确处理切分 `\r\n` 对的块边界。读取失败时关闭 reader 并保留错误，确保原始错误不被清理失败掩盖。
  - **readBytes 和 readByteRange** 从 VFS 字节流读取原始二进制。`readBytes` 强制 `maxBytes` 上限，超出时以 `FS_TOO_LARGE` 拒绝。`readByteRange` 跳过 `offset` 字节前缀后收集最多 `length` 字节——供 workspace-files 控制器用于有界文件预览。
  - **writeText 创建父目录**——写入前通过 `vfs.mkdir(parentDir, { recursive: true })`，因为 VFS 路径可能不存在。
  - **stat/lstat 对 ENOENT 返回 undefined**；其他错误传播为 `FS_IO_ERROR`。

### 占位件 EdgeFileUploadsStub

`EdgeFileUploadsStub`（29 行）注册为 `ctx.fileUploads`，拒绝所有上传操作。上游 workspace-files 控制器需要该服务存在；占位件在明确传达"Edge 不支持文件上传"的同时防止运行时错误。

### 直接复用 ToolFs

`dsh-tool-fs` 原封安装。四个模型工具使用 `ctx.fs`（解析为 `EdgeFileSystem`）。工具 schema、保护逻辑、diff 输出格式和行号显示都是上游代码。

### dsh-sandbox（无补丁）

早期版本曾为 `dsh-sandbox` 打补丁，移除其 `node:fs` 和 `node:os` 导入。该补丁已在 [#125](https://github.com/pawaca/dsh-edge/pull/125) 中移除：现在这个包原样加载，没有安装 `ctx.sandbox` 服务，`EdgeFileSystem` 也从不调用 `canonicalPath()` 或 `writableRoots()`。见 [沙箱](Sandbox-zh)。

## Edge 没有改什么

  - 工具定义和参数 schema（read/write/edit/read_image）
  - 写入保护语义（createIfAbsent、replaceIfVersion）
  - 编辑原子性和匹配验证
  - 错误码及其稳定分类
  - 观察策略事件（fs/write-intent、fs/edit-intent、fs/observed）

## 性能特征

### VFS I/O

所有文件操作通过 Cloudflare Computer 的 VFS，这是一个基于 SQLite 的虚拟文件系统，限定在 workspace 内。读写很快（没有传统意义上的磁盘 I/O），但受 DO 存储限制约束。大文件可能在触及上游 `FS_TOO_LARGE` 字节上限之前就碰到 VFS 存储限制。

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
| EdgeFileSystem | 替换 | 386 行——VFS 委托 + 流式传输 + AsyncLocalStorage |
| EdgeFileUploadsStub | 占位件 | 29 行——拒绝上传 |
| ToolFs (read/write/edit/read_image) | 复用 | 一行 `ctx.plugin()` 调用 |
| dsh-sandbox | 复用 | 自 #125 起不再打补丁；EdgeFileSystem 不调用它 |

> **关键观察**：EdgeFileSystem 是教科书式的能力接缝替换——上游定义抽象 `FileSystem` 类，Edge 提供平台相关后端。0.15.0-alpha.1 升级带来了真实的分块流式传输（`streamText`）和二进制读取（`readBytes`、`readByteRange`），缩小了与上游契约的差距。工具层和保护逻辑完全运行上游代码。
