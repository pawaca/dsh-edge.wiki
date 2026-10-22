# 工作区文件 API
上游工作区文件预览与观察服务的 Edge 适配。

上游包：`@deepseek-ai/dsh-api-workspace-files`

## 上游提供了什么

工作区文件 API 为浏览器侧边栏的文件预览功能提供只读的文件访问能力，通过组合文件系统读取会话工作区中的文件。它暴露六个读取方法和一个观察流，全部以 Session 身份为作用域：

| 方法 | 返回值 | 用途 |
|---|---|---|
| `stat(path)` | `WorkspaceFileStat` | 文件身份标识、版本号和字节大小 |
| `read(path, range)` | `WorkspaceFileText` | UTF-8 文本的一个行窗口（1-based 偏移，可配置页大小） |
| `readBytes(path, range)` | `WorkspaceFileBytes` | 原始字节的一个窗口（0-based 偏移，base64 编码） |
| `readAll(path)` | `WorkspaceFileBytes` | `maxFileBytes`（默认 32 MiB）以内的完整文件 |
| `readRelated(path, relativePath)` | `WorkspaceFileBytes` | 从基础文件目录解析出的相关文件的完整字节 |
| `list(path)` | `WorkspaceDirectoryListing` | 工作区目录的直接子项 |
| `changes()` | 流 | 工作区根目录内的文件系统观察事件 |

关键设计决策：

- **文件读取可以超出工作区范围** — `read`、`readBytes`、`readAll`、`readRelated` 和 `stat` 接受组合文件系统可读的任意路径。只有 `list` 和 `changes` 强制工作区边界。
- **分页而非整文件** — `read` 每次返回一个行窗口并携带版本跟踪。超大文件每次请求只消耗一页内存。
- **字节窗口不做解释** — `readBytes` 返回 base64 数据，不做 UTF-8 验证，因此二进制文件（图片、wasm）可以在 `read` 会报 `not-text` 的地方正常读取。
- **以 Session 为作用域** — 每个方法在线上协议中携带 Session 身份标识。Host 从 Session header 解析工作区根目录；冷 Session 使用持久化的 `stat`。

### 错误码

`workspace-file/not-found`、`workspace-file/outside-workspace`（仅目录列表）、`workspace-file/too-large`、`workspace-file/not-text`、`workspace-file/not-regular-file`、`workspace-file/not-directory`。

### 客户端资源提供者

浏览器导出注册一个 `file` 资源提供者到 `ctx.resources`。组件通过 `useResource<'file'>(address)` 使用 `session/<sessionId>/<path>` 地址。每个 Session 共享一个受监督的 `changes` 流服务所有被关注的文件；连接丢失时通过 Gateway 监督器重连。

## Edge 改了什么

### 复用 上游 `WorkspaceFiles` 服务

Edge 直接安装上游的 `WorkspaceFiles` cordis 插件：

```text
session-store.ts:
  const { WorkspaceFiles } = await import('@deepseek-ai/dsh-api-workspace-files')
  await workspaceFilesContext.plugin(WorkspaceFiles, { ... })
```

插件挂载在一个隔离上下文中，提供 `sandboxPolicy`（工作区根 = `/workspace`）。Typert 描述符注册后供浏览器远程访问。

### 适配 VFS 文件系统绑定

上游服务通过 `ctx.fs` 读取。Edge 提供 `EdgeFileSystem`，将调用委托给 Cloudflare Computer VFS。工作区文件服务看到的是与上游完全相同的 `FileSystem` 接口——它不知道自己在从 SQLite 而非真实磁盘读取数据。

实例通过 `withWorkspaceFiles()` 桥接 VFS 访问：

```text
instance.ts:
  private async withWorkspaceFiles<T>(read: (files) => Promise<T>): Promise<T> {
    using workspace = await getWorkspace(this)
    return await read(workspace.fs)
  }
```

### 适配 `changes` 流端点

`workspaceFiles/changes` 端点在 WebSocket 网关中接受特殊处理以支持流式 Remote：

```text
instance.ts:
  if (endpoint === 'workspaceFiles/changes') {
    // 流式生成作为长期 WebSocket 订阅处理
  }
```

### 扩展 文件上传（0.28.0）

0.28.0 之前，`edge-file-uploads-stub.ts` 拒绝所有上传。自 0.28.0 起（[#356](https://github.com/pawaca/dsh-edge/pull/356)），上游 `dsh-client-file-upload` 以 `EdgeFileUploads`（`edge-file-uploads.ts`）挂载，上传文件存储在 VFS 的 `/.dsh/attachments/v1` 之下，上述读取方法可以读到它们。见[附件](Attachment-zh)。

### 桥接 `/api/file`（0.28.0）

上游的 `/api/file` 路由（`SessionMediaReferences`）按路径提供消息中提到的工作区文件，例如模型刚画好的图表。自 0.28.0 起（[#355](https://github.com/pawaca/dsh-edge/pull/355)），Durable Object 把它作为 connection 路由分发（见 [HTTP 服务器](HTTP-Server-zh)）。路径检查、访问策略、大小上限和响应头由上游自己的 `HEAD` 处理；之后 Edge 从 VFS 流式返回正文（`EdgeFileSystem.readStream`，以 `HEAD` 报告的大小为上限），而不是像上游那样把整个文件读进内存。文件不存在时返回 404。

## Edge 没改什么

- 全部六个读取方法及其语义
- 基于行窗口的分页与版本跟踪
- 字节窗口与 base64 编码
- 目录列表的工作区边界检查
- 错误码及其类型化详情
- 配置默认值（2 MiB 页面上限、32 MiB 完整文件上限、5000 行默认页面）
- 客户端资源提供者与 `useResource` 集成

## 性能特征

### 文件读取
所有读取经过 `EdgeFileSystem` → Computer VFS → SQLite。文本分页只读取到窗口结束后的第一个字符，因此大文件不会被整体加载到内存。字节窗口同样有界。

### 变更流
Edge 目前缺少仪器化的文件系统观察（`fs/observed` 事件）。`changes` 流会发出 `ready` 但可能不会为通过 bash 工具做的修改产生文件变更帧。通过 `ctx.fs.writeText` / `editText` 做的修改会发出观察事件。

### 目录列表
`list` 调用 `ctx.fs.listDir`，后者通过 `readChildren()` 查询 VFS SQLite（每次 SQL 查询 128 个条目分页）。`maxEntries` 上限（默认 2000）截断的是响应，不是底层查询。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| WorkspaceFiles 服务 | **复用** | 一个 `ctx.plugin()` 调用 + 隔离上下文 |
| Typert 描述符 | **复用** | 从上游 `/typert` 导出注册 |
| VFS 文件系统绑定 | **适配** | `withWorkspaceFiles()` 桥接 Computer VFS 到 `ctx.fs` |
| `changes` WebSocket 流 | **适配** | 实例网关中的特殊端点处理 |
| 文件上传 | **扩展** | 基于上游 `FileUploads` 的 `EdgeFileUploads`（0.28.0） |
| `/api/file` | **桥接** | 上游路由；正文从 VFS 流式返回（0.28.0） |
| 客户端资源提供者 | **复用** | 上游浏览器 bundle，无 Edge 专有代码 |

> **关键观察**：工作区文件 API 几乎完全是上游代码。Edge 提供文件系统后端（EdgeFileSystem）和变更流的 WebSocket 管道——服务、读取逻辑、分页、错误处理和客户端资源提供者全是上游的。
