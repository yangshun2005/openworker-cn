# OpenWorker Service Helm chart

安装带认证的 API/TLS 入口、OpenShell 配置控制器、worker Deployment 以及独立的 Kubernetes 容量控制器。PostgreSQL 和 NVIDIA OpenShell 是明确的外部依赖。本 chart 不创建云账号、集群、节点池、数据库、镜像仓库或公网负载均衡器。

同一 chart 可用于本地集群、EKS、GKE 或 AKS；云环境认证仍是独立步骤。基础设施运维方负责提供 DNS/TLS、镜像分发、PostgreSQL、OpenShell 可达性和 Secret。容量协调器不需要 AWS/GCP SDK。不要把本地 ARM64 认证理解为云环境或 x86-64 认证。

## 必需输入

- `image`：不可变的服务镜像 digest，其匹配的 ToolRunner 镜像放在
  `config.openshell.image`。两者都必须对目标集群可用。
- `config`：非密钥的服务端配置（见本地包）。使用
  `runner: /opt/openworker/openworker`、`bundle: /opt/openworker/bundle`、
  `database_env: OW_PG_URL`、`database_ca: /run/service/pg-ca.crt`、
  `api_token_file: /bootstrap/admin-token`、`state_root: /state`。
- `secrets.*` 引用的现有 Secret（名称见 `values.yaml`）：

| Secret | 键 | 挂载到 |
|---|---|---|
| database | `database-url`、`pg-ca.crt` | API、worker、控制器、bootstrap |
| openshell | `ca.crt`、`tls.crt`、`tls.key` | 仅 worker 和配置控制器 |
| apiTLS | `tls.crt`、`tls.key` | 仅 TLS sidecar |
| bootstrap | `admin-token`、`probe`、`probe.json` | 仅私有 bootstrap Job |
| probe | `curl.conf`，含只读探针 bearer 头 | 仅 API 就绪检查 |
| model（可选） | `openai` 和/或 `anthropic`，原始密钥值 | 仅 worker |

不要把 token/密钥值写入 Helm values 或 Terraform state。使用基础设施授权的安装器、外部 Secret 集成或云密钥存储绑定来提供 Secret。模型凭据目前在 worker 启动时加载；轮换需要受控的 worker 滚动重启。REST 配置端点不接受明文提供商凭据或任意提供商端点。

私有 bootstrap Job 创建 Schema 和初始 admin token（默认有效期一小时），然后安装显式探针身份。`probe.json` 是凭据规范；请为其设置过期时间，并在到期前轮换其 Secret/凭据。长期运行的安装必须自行负责探针和 TLS 续期。本地安装器在认证时使用 24 小时探针凭据和 30 天 TLS 证书。初始化完成后，设置 `bootstrapEnabled: false`，并在管理员注册后移除 bootstrap Secret/Job。Bootstrap 重试不会重新开放认证，也不会延长原凭据的有效期。基础设施管理员恢复是私有命令；没有 HTTP 重置路由。

## 副本归属

默认的 `manual` worker 池从 Kubernetes 默认的单副本开始。通过 `ows pool scale` 使用预期修订版进行扩缩。Helm 省略 `spec.replicas`，因此升级不会重置运行中的手动容量。控制器在首次注册时记录 Deployment UID，此后拒绝接管同名替换。

- `manual`：服务控制器在 `maxReplicas` 内协调期望副本数。
- `autoscaled`：运维方提供的 HPA 拥有副本；REST 扩缩请求被拒绝。
- `gitops`：Helm/GitOps 提供 `worker.replicas`；REST 扩缩请求被拒绝。

更改归属、目标身份或上限需要明确的基础设施变更和注册/协调计划；实时 REST 调用无法改写它们。当前一个 chart 提供一个 `default` worker 池。多个独立服务/命名空间通过独立 release 支持；这不代表支持任意多池或多租户管理。

`worker.slots` 是滚动发布时的设置，不是实时按会话调节的开关。
`terminationGracePeriodSeconds` 必须大于 `worker.drainSeconds + 60`（45 秒用于运行时清理，15 秒余量）。Worker 在收到 SIGTERM 时停止接收新任务，完成或暂存活动工作，并在明确的截止时间/第二次信号时中断。缩容到零会将会话保留在 PostgreSQL 及其 OpenShell 环境中。API 分别报告期望、就绪和排空中的容量。Pending pod 不会导致服务创建云节点或扩大支出上限。

## 权限边界

只有平台控制器获得其 audience 授权访问 Kubernetes API 的 token。其命名空间 Role 可以读取其指定的 worker Deployment、读取/修补该 Deployment 的 `scale` 资源以及列出 pod。它不能创建 pod、读取 Secret、更改 RBAC 或提交任意 manifest。API/worker/配置 pod 没有 Kubernetes API token。由于 pod 列表是命名空间范围的，请使用专用命名空间。Deployment/pod 标签将容量观测绑定到服务和池。

API 和 worker 状态目录是临时的：权威会话状态在 PostgreSQL 中；工作区文件在注册的 OpenShell 环境中。不要挂载共享主机 home 目录。为你的 CNI 以及批准的数据库、网关、模型和 Kubernetes API 目标添加入口/出口 NetworkPolicy；本 chart 不声称在所有 CNI 上强制实施网络策略。

服务仅使用 ClusterIP。通过你选择的负载均衡器/入口暴露其 HTTPS 端点，不要绕过 bearer 认证或 TLS 验证。UI（添加后）将使用此 REST 端点；它不需要直接的数据库或 Kubernetes 凭据。

## 本地认证

`deploy/service/kubernetes-local.mjs` 在显式命名的 kind 上下文上创建专用的 `ow-service-m4-*` 命名空间。它使用 PVC 支持的 PostgreSQL fixture 和现有 OpenShell 网关。它从不更改默认 kubecontext 或触碰其他命名空间。可复现的测试流程见 M4 快速入门。

## 升级边界

M4 chart 支持兼容 M4 安装的 worker/API 滚动重启。升级早期 M3 服务数据库之前，停止旧 API 写入方，运行新的私有迁移命令，然后一起启动 M4 角色。混合代际 M3/M4 的准入/配置行为未认证。不要假设同版本 pod 滚动成功就能证明跨版本数据库兼容。

托管 chart 禁用旧版参考 API 兼容性。所有应用流量使用 `/v1`；调用方无法通过旧的 configured-agent 端点绕过 release 激活。仅恢复模式会在配置和 Kubernetes 容量控制器访问依赖之前阻止它们。

## 可选管理 UI

设置 `managementUI.enabled`、digest 固定的 UI `image`、HTTPS `publicOrigin` 和 HTTPS API `serviceUrl`。当 API 使用私有 CA 时，添加包含 `ca.crt` 的 `caSecret`。本 chart 创建独立的 `<release>-ui` Service/Deployment，不带数据库、模型、网关或 Kubernetes 凭据。提供保留 Host 和 Origin 并禁用流缓冲的 TLS 入口。UI 运行单副本；滚动发布需要浏览器重新登录，但不会中断 harness 会话。

构建/运行细节和认证限制见
[管理 UI 指南](../../../harness/service-ui/README.md)。

### 可选 agent 录制

除非存在 `config.observability`，否则录制保持禁用。对于同一 PostgreSQL 目标，使用独立连接和 Schema：

```yaml
config:
  observability:
    schema: ow_observability
    queue_capacity: 1024
    retention_days: 30
```

要选择单独的 PostgreSQL 数据库/服务器/凭据，额外设置
`secrets.observability: your-recording-database-secret`。该 Secret 包含
`database-url` 和 `ca.crt`。本 chart 提供 `database_env:
OW_OBSERVABILITY_URL` 和 `/run/observability/ca.crt`；入口点读取挂载的凭据，不将其放入 pod 环境规范或命令参数。可选的 `config.observability.database.timeout_ms` 控制其有界语句/连接超时。本 chart 要求验证 TLS。

该挂载独立于执行/模型/bootstrap 凭据，并提供给 harness 角色和迁移/bootstrap Job。它从不挂载到管理 UI 或 TLS 代理。Bootstrap 在正常启动前显式准备两个 Schema；单独目标失败不会静默选择执行存储。[Observability 指南](../../../docs/harness/guides/observability.md) 中的 API 使用当前服务 token/会话范围。实时管理 UI chart 保持独立。

### 可选 exporter 认证

将 `secrets.telemetry` 设置为现有 Secret，键为 `authorization`，包含 exporter Authorization 头值。Harness 角色和 bootstrap 将其只读挂载到 `/run/telemetry/authorization`；入口点提供 `OW_TELEMETRY_AUTH`。通过遥测头的 `value_env` 引用该环境变量名，使凭据保持在公共配置之外。UI 和 TLS sidecar 不接收此挂载。值为空时不挂载任何内容。

生产导出使用验证的 HTTPS。完整遥测配置示例和认证期间使用的显式本地中继见
[本地 Langfuse 指南](../../reference/LANGFUSE-LOCAL.md)。

### 评估 worker

设置 `config.observability` 后，本 chart 在共享集群节点上部署一个 eval worker。使用 `evalWorker.replicas` 和 `evalWorker.resources` 独立调整其规模。它读写执行数据库并暴露回环就绪检查。设置 `evalWorker.enabled: false` 暂停评分。已提交的作业保持排队，直到有 worker 可用。

设置 `config.observability.eval_model_judges: true` 启用模型评判。eval worker 随后接收 chart 配置的 `secrets.model` 和 `secrets.modelRegistry` 引用。现有模型配置文件授权仍然适用。

升级现有 release 之前，使用新镜像运行正常的执行存储迁移。这会添加评判声明字段以及重放和调度的表。已排队作业的检查点会保留。API 和 eval worker 使用相同的镜像修订版。

## Azure 构建产物存储（实验性）

使用 `kind: azure`、确切的 deployment/account/container、`tenant_id`、`client_id` 和 token 文件 `/var/run/secrets/azure/tokens/azure-identity-token` 配置 `config.artifacts`。原生 Rust 后端固定 Azure HTTPS 端点并要求工作负载身份；端点覆盖、客户端密钥、存储密钥和 SAS token 均被拒绝。

只有 API/worker harness 容器接收专用的 artifacts 服务账号和 audience 为 `api://AzureADTokenExchange` 的轮换 token。此 token 不授权 Kubernetes API 访问。本 chart 拥有显式投影，并要求 Azure webhook 跳过其 harness/TLS 容器，避免第二条注入凭据路径。控制器、平台、bootstrap 和 TLS sidecar 不接收 Azure 构建产物 token。角色/联合身份配置在本 chart 之外。

将 Azure Blob 数据访问范围限定到确切的构建产物容器，并将联合身份绑定到 `system:serviceaccount:ow-service:ows-artifacts` 加上原始 AKS 颁发者。本地 Helm/后端测试通过；实际 AKS 准入、OIDC/RBAC/私有 Blob DNS 和 OpenShell 运行时仍是实机试验门槛。见
[Azure 部署指南](../../../docs/harness/guides/azure.md)。