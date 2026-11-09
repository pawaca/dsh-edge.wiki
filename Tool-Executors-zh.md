# 工具执行器（0.35 alpha）

Harness 0.2.2 将 native 与程序化工具执行拆为已发布的执行器插件。Edge 挂载这些插件，由会话作用域配置选择执行方式，替代原有 agent-tool-presentation 组合。

native 工具仍为通用路径。提供方可用时，PTC 使用已有 Edge Worker Loader 运行时；Direct 模式不会获得不受支持的 Worker Loader 能力。Edge 自有 bash 和文件系统搜索适配器保留公共工具契约。

参见 [alpha 升级说明](Harness-0.2.2-Upgrade-zh)和 [PTC 运行时](PTC-Runtime-zh)。原 Tools/PTC 页面细节描述历史基线。
