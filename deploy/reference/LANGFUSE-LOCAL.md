# 持久化本地 Langfuse

用于持久化的本地开发安装。一次性导出测试夹具通过 `qualify-exports.mjs` 提供。本方案在现有 **kind** 集群上运行固定版本的 Langfuse web/worker、PostgreSQL、Redis、ClickHouse 和 MinIO 镜像。四个 PVC 在 Pod 替换后保留 Langfuse 数据。测试框架保留自己的 PostgreSQL 录制连接；Langfuse 的 ClickHouse 不是测试框架的存储适配器。

## 启动另一个本地 Langfuse 安装

前置条件：Node 20+、kubectl、专用的本地 kind 上下文，以及可用的 PVC 供应。先将 `export-qualification-images.json` 中的不可变厂商镜像缓存/导入该集群。这些镜像需预留数 GiB，演示与测试框架合计需约 6–8 GiB Docker 内存。这些本地限制不是生产环境容量建议。

创建私有配置文件：

```json
{
  "kubeconfig": "/absolute/path/local-kind.kubeconfig",
  "context": "kind-my-local-cluster",
  "namespace": "ow-langfuse-mytest",
  "port": 59600
}
```

```sh
# 选择一个全新的、被 gitignore 的状态目录；init 会拒绝已存在的状态。
node deploy/reference/langfuse-kubernetes-local.mjs init \
  .ow-service-my-langfuse /private/local-langfuse.json
node deploy/reference/langfuse-kubernetes-local.mjs up .ow-service-my-langfuse
```

`up` 会校验命名空间归属、复用已生成的凭据和 PVC、应用安装并等待就绪。它不会重置账户、替换数据、安装 OpenShell，也不会配置 agent/model。删除集群或移除 PVC 仍会销毁此本地存储；PVC 持久化不是备份。没有自动销毁命令。

## 测试框架接线

实际在线测试使用了新构建的 Linux 服务和匹配的 ToolRunner、现有 OpenShell 网关、worker 挂载的 Anthropic 密钥、管理 UI 中的 ask-mode 工具审批，以及 PostgreSQL 录制。导出使用现有 `langfuse_v4` OTLP 方言，仅捕获元数据。全部 22 条运行范围内的源记录均通过 span ID、trace ID、父级和匿名会话 ID 与 Langfuse 匹配；其额外的存储/生命周期记录不携带重复的模型用量。

对于 Helm，`secrets.telemetry` 指定一个现有 Kubernetes Secret，其 `authorization` 文件包含导出器 Authorization 头值。它以只读方式挂载到测试框架的 roles/bootstrap，而非 UI 或 TLS sidecar。入口点将其导出为 `OW_TELEMETRY_AUTH`；公共配置引用该名称：

```json
{
  "telemetry": {
    "endpoint": "https://your-langfuse.example/api/public/otel",
    "deployment": "your-deployment",
    "signals": ["traces"],
    "acknowledgement": "langfuse_v4",
    "headers": [
      {"name": "Authorization", "value_env": "OW_TELEMETRY_AUTH"},
      {"name": "x-langfuse-ingestion-version", "value": "4"}
    ],
    "content": {"capture": "metadata"}
  }
}
```

本地集群在每个测试框架 Pod 中使用固定的回环 nginx 中继来访问命名空间内的 Langfuse HTTP 服务。该中继不接收任何模型/导出器密钥卷，且上游固定。这是明确的本地开发桥接，不是建议通过明文暴露生产遥测。生产收集器/Langfuse 端点请使用经过验证的直接 HTTPS。若替换演示的 Helm 发布版本，必须重新应用手动添加的本地中继。