# OpenWorker + OpenShell：本地 Kubernetes 参考

两个 harness API Pod、两个 worker Pod、已验证的 TLS、PostgreSQL 和 S3 构建产物，真实工具运行在单独安装的 OpenShell 网关/沙箱中。模型是确定性的：这验证的是部署与恢复，不是 AI 质量。不需要 AWS 账户、供应商密钥、应用镜像中的 Python 运行时、Docker socket 挂载、特权 harness Pod 或公共端点。

可复用的 chart 位于 `openworker/`。它**不**安装 PostgreSQL、对象存储、OpenShell、CNI、证书颁发机构或身份提供方。它连接这些独立管理的资源。`local.mjs` 提供隔离的开发后端 fixture；这些 fixture 不是生产数据库 chart。

## 前提条件与兼容性

- 专用 kind Kubernetes 集群及显式 kubeconfig/context、Docker、Node 20+、OpenSSL、kubectl 和 Helm。切勿将此验证指向客户状态。驱动会拒绝非 kind/非预期 context 及无关命名空间。
- 由集群管理员安装的强制 CNI 和 Agent Sandbox CRD/控制器。遵循 `../local/README.md` 并运行其网络策略探测。我们在 Docker Desktop 内的 Linux ARM64 节点上测试了 Kubernetes 1.36.4、Calico 3.33.0、Agent Sandbox 1.0.6、Helm 3.22.0 和 kind 0.33.0。
- 独立的上游 OpenShell 0.1.3 发布版本。OCI chart 摘要
  `sha256:44ec11bbf264fde0b65c804c856113a4dd322731a8b3803315724357855a434b`；
  下载归档 SHA-256
  `5a82e27d6cf4089fa16d96c87d9fc0fe62f65fa05341465bc749ba5ab91abb33`。
  本地驱动在安装前校验归档。其上游路径为实验性；不要从本地通过推断客户生产就绪。

OpenShell 以 `allowUnauthenticatedUsers=false`、已验证 TLS 及其基于证书的调用方身份运行。实时测试使用客户端证书创建环境，并验证同一 gRPC API 拒绝无证书的调用方。API Pod **仅获得网关 CA**，不获得其私有客户端密钥；worker/环境供应获得客户端凭据。这取代了此新版本中旧的仅端口转发开发主体设置；旧参考网关未被修改。客户 OIDC、证书轮换和信任域/租户设计仍为独立工作。
当前 harness 适配器使用证书认证；仅 OIDC 的网关需要额外的客户端集成。不要启用未认证访问来绕过该不匹配。

## 构建并导入镜像

计划替换 worker 时，参见[排空](../reference/DRAINING.md)。
chart 默认 300s 排空 + 45s 清理 + 15s 余量，并拒绝更短的终止宽限期。为版本固定会话保留兼容的旧池；仅滚动 Deployment 不会迁移这些身份或沙箱存储。

在仓库根目录，正常源码构建镜像使用：

```sh
docker build --target runtime -f deploy/containers/Dockerfile -t openworker-harness:local .
```

Dockerfile 使用锁定的 Cargo 依赖构建两个原生二进制；其最终镜像包含服务器、匹配的工具运行器和示例 coworker。
它从构建上下文中排除本地状态/凭据。真实应用请用经过审查的 coworker/工具分发包替换捆绑示例。
基础镜像已固定；apt 包更新意味着重建并非字节一致。
生产镜像签名、SBOM 和镜像仓库发布未在此自动化。

对于本地预构建镜像工作流，将匹配的已剥离 Linux 二进制放入 `.ow-helm/build/{openworker,openworker-server-reference}`：

```sh
docker build --target prebuilt -f deploy/containers/Dockerfile -t openworker-harness:local .
docker build -f deploy/local/runner.Dockerfile -t openworker-runner:local .ow-helm/build
node deploy/helm/load-images.mjs /path/to/kind YOUR_KIND_CLUSTER openworker-harness:local openworker-runner:local
```

确保 runner 镜像包含与 harness 镜像**相同的 Linux 可执行文件**；harness 固定其身份。
加载器导入所选 CPU 平台并返回 manifest 摘要镜像引用。它不会混淆 Docker 配置 ID 与 manifest 摘要，不会推送到镜像仓库或清理镜像。依赖可由 kind 正常拉取。

对于源码构建路线，从该镜像提取 `/opt/openworker/openworker` 到新的临时 runner 构建上下文，然后构建 `../local/runner.Dockerfile`。
不要替换为无关的本地编译二进制。发布/加载两个镜像并在配置中使用其精确摘要。

## 首次安装

在 Git 外创建非机密输入 JSON（替换所有占位符）：

```json
{
  "kubeconfig": "/private/server.kubeconfig",
  "context": "kind-YOUR_KIND_CLUSTER",
  "helm": "/absolute/path/to/helm",
  "image": "docker.io/library/openworker-harness@sha256:YOUR_MANIFEST_DIGEST",
  "runnerImage": "docker.io/library/openworker-runner@sha256:YOUR_MANIFEST_DIGEST"
}
```

```sh
node deploy/helm/local.mjs init /private/input.json
node deploy/helm/local.mjs openshell
node deploy/helm/local.mjs fixtures
node deploy/helm/local.mjs install
node deploy/helm/local.mjs environment
node deploy/helm/qualify.mjs
```

固定开发命名空间为 `ow-helm-shell` 和 `ow-helm-eval`；发布为 `ow-shell` 和 `ow`。另一副本请使用单独的专用 kind 集群。
共享集群前提条件被复用，绝不替换。驱动记录所有权注解并拒绝其他安装的命名空间。`init` 拒绝已存在的私有目录：它绝不替换数据库密码或已撤销密钥。状态保留在 gitignored 的 `.ow-helm/`（0700）下，含私有凭据/配置文件。本地证书有效期为 **30 天**；过期时使用刻意续期流程，而非 `init`。

`install` 以零副本创建 chart，运行显式一次性迁移、管理员引导和最小 observer/probe-key Job，然后启用 API/worker 副本。这是首次设置，不是常规升级命令。失败的 Job 不会自动重试：干预前检查其状态/日志。
引导使用现有 registry；重启不会恢复已撤销凭据。
`environment` 在精确重试时保存相同的持久创建回执；它绝不能创建替代沙箱来掩盖不确定的供应结果。

开发 PostgreSQL 和 SeaweedFS 实例使用保留的 PVC。PostgreSQL 要求远程连接使用 TLS。S3 仅通过 TLS 代理暴露；其原始 API/管理端口被 NetworkPolicy 阻止。其 CA 通过新的可选 S3 `ca_file` 显式配置；证书验证绝不禁用。测试从实际沙箱文件工具结果创建对象。

## 使用现有基础设施的 chart

提供经过审查的非机密 `config` 值，匹配参考服务器和现有 Secret 名称。除非启用显式仅本地逃生口，chart 在可变镜像引用、明文数据库/OpenShell 配置、无效容量或缺少必需 Secret 时失败。它不授予 K8s API 访问。

| 输入 | 内容 / 挂载 |
|---|---|
| `secrets.database` | `url` → `OW_SERVER_DATABASE_URL`；已验证数据库 TLS。 |
| `secrets.databaseCA` | `ca.crt` → `/database-ca/ca.crt`。 |
| `secrets.openshell` | 网关 `ca.crt`、`tls.crt`、`tls.key`；API 投影仅获得 CA。 |
| `secrets.apiTLS` | API sidecar 的 `tls.crt`、`tls.key`；证书中包含 Service DNS。 |
| `secrets.probe` | `curl.conf` 含 observer bearer 头，绝不含管理员密钥。 |
| `secrets.objectStore` | 可选 S3 凭据环境变量；仅 API。云上优先在验证后使用工作负载身份。 |
| `secrets.objectStoreCA` | 可选私有对象存储 `ca.crt`；仅 API。 |
| `secrets.model` | 可选模型凭据环境变量；仅 worker。 |

API 仍绑定**其 Pod 内的 127.0.0.1:8080**。非 root TLS sidecar 暴露 8443，其 ClusterIP Service 暴露 443。请求仍需 API bearer；TLS 不替代授权。SSE/大 body 缓冲已禁用，超时有界。同 Pod 容器是一个信任边界。此 chart 不创建 Ingress、LoadBalancer、外部 DNS 或公共暴露。

`config` 属于操作员；切勿将机密值放入其中或 Helm values（Helm 保留发布 manifest）。Config/凭据 subPath 挂载在轮换后需要显式 Pod 滚动；没有静默实时重载。控制器本地 `/state` 是临时的；PostgreSQL、S3 和沙箱 PVC 持有持久数据。
不要为此多副本 chart 选择文件系统构建产物存储。

API 就绪检查已验证的 API/数据库路径。存活检查仅检查进程存在：数据库中断移除就绪而非强制 API 重启循环。Worker 在不可用 DB 连接时故障停止，Kubernetes 重启它们；Running/Ready 不能证明模型/工具依赖健康。
API 数据库连接被污染后，数据库健康时显式滚动 API Pod 一次；此 chart 不添加自动重连监督器。
终止宽限期默认 360s（300s 排空 + 45s 清理 + 余量）；已启动的外部效果绝不盲目重放。

NetworkPolicy 允许 DNS 和选定内部服务端口。为数据库、网关、对象存储、模型和遥测目标添加显式 `network.serviceNamespaces`/`extraEgress`，为应用调用方添加 `clientNamespaces`。
不要假设命名空间允许列表提供租户隔离。本地 fixture **未启用**模型/互联网出口。OpenTelemetry 通过显式 HTTPS `config.telemetry.endpoint` 和匹配出口可选；chart 不隐式安装收集器或仪表板。Compose 控制台保持独立；可选 Task Desk 通过 `taskDesk` 值配置。当前集成和 AWS 部署路径参见[部署选项](../../docs/harness/guides/deployment.md)。

## 检查、升级和停止

所有 kubectl/Helm 操作必须包含显式 kubeconfig/context。
本地检查 HTTPS API：

```sh
kubectl --kubeconfig /private/server.kubeconfig -n ow-helm-eval port-forward service/ow-openworker 9443:443 --address 127.0.0.1
# 另一终端；切勿将 bearer 本身放入参数：
NODE_EXTRA_CA_CERTS=.ow-helm/private/api.ca.crt OW_API_URLS=https://localhost:9443 OW_API_TOKEN_FILE=.ow-helm/private/admin node harness/server-reference/client.mjs --session SESSION_ID
```

管理文件仅供此受信任本地操作员使用。为应用签发作用域操作员，切勿将管理员密钥发送到浏览器代码。

chart 变更使用 `node deploy/helm/local.mjs upgrade`，而非 `install`。
升级不伴随自动 DB 迁移、降级或供应商切换。
真实升级前审查版本兼容性并协调备份。
暂停此本地实例：先将 API/worker Deployment 缩容到零并等待终止，再将 PostgreSQL/对象 fixture 缩容到零。恢复 fixture 并等待就绪后再 `upgrade`。如需检查工作区，保持 OpenShell/沙箱运行。切勿删除命名空间/PVC 或卸载网关作为重启捷径；那可能丢失数据或孤立活动沙箱。`helm uninstall ow` 仅移除 harness 资源，不移除单独供应的 Secrets/PVC/数据库/OpenShell。

## 验证与限制

版本变更使用[并排池和升级运行手册](../reference/UPGRADES.md)。
Worker 就绪现在检查数据库和已验证的 OpenShell 网关；它不会使不同执行身份可互换。

```sh
HELM=/absolute/path/to/helm node --test deploy/helm/chart.test.mjs
node deploy/helm/qualify.mjs
```

验证断言 TLS 和角色拒绝、未认证网关拒绝、真实文件工具、worker/API 替换后的待批准身份、连续 SSE、TLS S3 上传/下载、项目外内核拒绝、工作负载中无 Docker/Kubernetes 凭据、随附 Node 客户端 HTTPS 恢复，以及替换两个 API 后的结果/撤销。它留下演示会话和构建产物；最新报告为私有 `.ow-helm/qualification.json`。

这是一个本地 ARM64 节点，不是多 AZ HA、EKS/AKS、Windows、负载测试或备份/恢复演练。数据库/对象存储 fixture 有意保持简单。
生产后续包括托管存储/IAM、自动 TLS 续期、机密管理器、入口/用户身份、镜像发布/签名、租户配额、备份/恢复、可用性/升级测试和资源/成本估算。未来 AWS 安装器中保留独立的上游 OpenShell 生命周期。