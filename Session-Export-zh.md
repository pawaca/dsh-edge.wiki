# 会话导出（0.35 alpha）

复制 Markdown 最多允许 2,048 个事件，存储输入、解码 JSON 和最终 UTF-8 输出分别限制为 4 MiB。在加载完整载荷前预检，超限返回 HTTP 413。更大历史请使用已有流式 ZIP 路径 **下载会话日志**。

每个 Durable Object 只允许一个复制占用名额直到响应完成。重叠请求在 SQL 读取和格式化前返回带 Retry-After 的 HTTP 429；取消或停滞响应会释放名额，截止时间为 30 秒。这些字节和并发限制不等同于测得整个 isolate 的内存峰值。

范围与验证见 [alpha 升级说明](Harness-0.2.2-Upgrade-zh)。
