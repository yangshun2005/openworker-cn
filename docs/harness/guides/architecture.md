# OpenWorker 如何融入你的应用

应用负责产品体验，harness 负责运行 agent。

应用选择模型、注册工具、识别用户，并决定用户可访问哪些会话。OpenWorker 负责协调模型调用、工具、审批、对话状态和委派工作。

![应用、SDK、harness、模型与执行边界。](../assets/architecture.svg)

## Agent、会话、轮次与模型调用

| 概念 | 含义 |
| --- | --- |
| Agent | 可复用的定义：指令、模型、工具和策略。 |
| 会话 | 一次持久对话，包含其执行状态和附件。 |
| 轮次 / 运行 | 由提交消息触发的工作；可包含多次模型调用和工具调用。 |
| 模型调用 | 向提供商发起的一次请求。失败的尝试和重试属于该调用的执行过程。 |
| 工具 | Agent 可调用的应用回调、内置能力或 MCP 集成。 |

后续消息复用同一会话。保存会话引用，以便重启后恢复。修改 Agent 的不可变定义时，创建新的 Agent 标识。会话不是用户账户：所有权和访问控制由你的应用负责。

## 在应用内运行

| 应用 | harness 运行位置 |
| --- | --- |
| Rust 应用 | 进程内嵌；当所选执行特性需要时，附带一个辅助进程。 |
| TypeScript 桌面应用 | 托管的 Rust 子进程；UI 通过 IPC 与受信任的主进程通信。 |
| Node Web 应用 | 与服务器并存的托管 Rust 子进程；浏览器调用应用的 API。 |

SDK 负责启动和关闭其托管的进程。SQLite 保存本地执行状态。持久化的应用数据目录或挂载的容器卷可让会话在进程替换后存活。执行工作仍需进程；关闭应用不会留下独立的云端 agent 继续运行。

此配置请参阅[桌面](desktop.md)或[Web](server.md)指南。

## 连接共享服务

```text
Browser or desktop UI
        │ your application's authenticated API
Application server
        │ OpenWorker service API
API nodes ───────── PostgreSQL execution state
        │
Agent workers ───── model providers
        │
Execution environment / OpenShell sandbox
        └─ ToolRunner → files, processes and network
```

API 节点接收工作；worker 执行 agent 循环。持久状态支持在另一个 worker 上恢复。恢复会核对不确定的工具结果，而不是假定中断的写入失败。执行环境有独立生命周期；仅靠 worker 恢复无法重建丢失的工作区。

**RuntimeProfile** 描述执行提供商、资源和权限。**环境**是已配置的实例。获授权的会话可共享一个实例，或使用独立环境。共享 agent 必须协调路径、Git worktree 和服务器端口。参见[部署选项](deployment.md)。

## 边缘应用实践

[InspectionBuddy](edge-inspection.md) 在工作站上放置轻量巡检 UI，并连接到站点本地的 OpenWorker 服务。示例将照片和决策保存在应用存储中，服务则保存持久 agent 会话和可选追踪。它还可在无集群的情况下本地运行，使用托管的 harness 进程。

## 了解工具在哪里执行

经 OpenShell 路由的内置工具在其沙箱内执行。Node 或 Rust 回调在应用进程中执行。添加工具名或工作区目录不会为任意代码创建隔离边界。[OpenShell](openshell.md) 提供执行隔离；[审批](alignment.md)和[护栏](guardrails.md)在此工作周围增加应用决策。

## 按需添加记录

运行和恢复 agent 需要执行状态。可观测性记录是可选的，使用独立的数据库配置。执行和记录可共用同一 PostgreSQL 服务器，也可使用不同服务器。导出到 Langfuse 或 OpenTelemetry collector 是另一个独立选项。

元数据足以展示延迟和用量。产品需要时再有意开启内容捕获。参见[可观测性](observability.md)。