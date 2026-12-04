# SDK 参考

使用公开的 SDK 接口构建应用。

各指南每次讲解一个任务。各包参考文档更详细地描述方法形态、配置和错误。请与已安装的发布版本对应；GitHub `main` 可能包含比已发布包更新的改动。

| 接口 | 指南与参考 |
| --- | --- |
| Harness 启动与关闭 | [桌面端教程](desktop.md) · [TypeScript 参考](../../../harness/typescript-sdk/README.md) · [Rust 参考](../../../harness/harness-sdk/README.md) |
| 提供方与凭据 | [模型与密钥](providers.md) |
| Agent 定义与工具回调 | [工具与 MCP](tools.md) |
| 会话创建、后续跟进与恢复 | [会话](sessions.md) |
| 结构化消息与文件 | [附件](attachments.md) |
| 委派与协同工作 | [子 Agent 与团队](subagents.md) |
| 流式传输、取消与中断 | [流式传输与重试](streaming.md) |
| 审批与审查 | [Agent 对齐](alignment.md) |
| 记录与导出 | [可观测性](observability.md) |
| 远程服务与管理 | [Service CLI](../../../harness/service-cli/README.md) · [部署](deployment.md) |

## 查找确切的类型

npm 包包含 TypeScript 声明。在编辑器中对着 `Harness`、`Agent`、`Session` 或某个配置类型使用“转到定义”，即可查看已安装版本。用你固定检出的版本生成 Rust API 文档：

```sh
cargo doc --manifest-path harness/Cargo.toml -p openworker-sdk --no-deps --open
```

发布版本固定与原生运行时要求，见[版本与安装](releases.md)。