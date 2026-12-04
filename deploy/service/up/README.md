# 从单个 YAML 部署 OpenWorker

用一份 `staging-deploy.yaml` 或 `prod-deploy.yaml` 完成部署选择及高级账户/基础设施覆盖。无需 setup-profile 文件。生成的发布清单、计划、凭据和恢复日志是独立的安装器产物，不是需要手工编写的额外配置。

完整的 [Azure、AWS 和本地示例](../examples/README.md) 展示了支持的 Schema。在当前发布版本通过全新云安装、Agent/恢复和清理资格验证之前，服务安装器仍为实验性。

```sh
owcluster deploy azure up --config staging-deploy.yaml --plan-only
owcluster deploy aws up --config prod-deploy.yaml --plan-only
```

去掉 `--plan-only` 即可审查/批准资源预配。`--accept-plan DIGEST` 和 `--accept-bootstrap DIGEST` 分别对已保存的确切审查结果进行非交互式批准。命令绝不会把不确定的结果当作重建资源的许可。用原始状态重新运行以协调未完成的工作。

## 应用选择

```yaml
apiVersion: ows/v1alpha1
name: my-agents
cloud:
  provider: azure
  subscriptionId: "11111111-2222-4333-8444-555555555555"
  region: westus2
nodes:
  count: 2
  instanceType: Standard_D4as_v7
managementUI:
  enabled: true
  port: 8444
observability:
  enabled: true
  retentionDays: 14
models:
  anthropic: {env: ANTHROPIC_API_KEY}
advanced:
  # Inline the provider/identity overrides shown in the complete example.
  release: /absolute/path/to/generated-release/release.json
  infrastructure: {}
  azure:
    resourceGroup: rg-my-agents
    setupObjectId: "22222222-3333-4444-8555-666666666666"
    setupPrincipalType: User
```

为便于阅读，片段省略了基础设施细节；请复制完整示例。支持固定节点数或 CPU/内存规格范围；自动扩缩容在路线图中。`models` 提供环境变量/文件凭据引用，目前支持 OpenAI 和 Anthropic。它不是通用的提供商路由配置 API。安装器在批准后私下暂存密钥。完成报告显示 `modelSmokeTest: not_run`；请通过服务 SDK 单独部署并提交 Agent。

## 高级输入与前提条件

`advanced.infrastructure` 内嵌了此前保存在 `setup.json` 中的已审查提供商输入。AWS 使用 `advanced.aws.operatorArn`；Azure 使用 `advanced.azure.resourceGroup`、`setupObjectId` 和 `setupPrincipalType`。`advanced.release` 选择一个已生成、经校验和验证的发布清单，其中固定了服务/运行器/UI 镜像及 chart/CA/OpenShell 产物。部署 YAML 中的相对路径相对于该 YAML 所在目录解析。生成的发布清单路径为绝对路径。旧版显式 `advanced.setupProfile` 导入仅为兼容性保留；新文件不使用它，也不使用隐藏的默认账户配置文件。

安装 `owcluster`、云 CLI、Docker、Helm、kubectl 和 OpenSSL。Azure 的可选管理 VM 还需要 kubelogin 和 SSH；AWS 的 SSM 桥接需要 Session Manager 插件。使用现有云身份登录。安装器需要已审查的预配/RBAC 范围，而不仅仅是登录成功。

当前 Azure 前提条件仍包括：已有的工作负载/控制资源组、Entra 管理员组、位于具有 ARM 部署访问权限的 RBAC Key Vault 中的版本化数据库密码，以及一个独立的固定清理镜像。AWS 需要已审查的安装器身份和版本化的 S3 清理包。原生批准/引导流程处理其支持的授权；它不会凭空创建所有账户前提条件。默认固定版本发现、账户设置向导和公开发布的发布产物仍属于独立的启动工作。

使用 `package.py --help` 打包匹配的发布版本：AWS 用 Linux ARM64，Azure 用 AMD64；启用 UI 时包含 `service-ui`。新的云部署需要已审查的 OpenShell 0.1.7 或 0.1.8 归档。当前版本不假设公共服务镜像或已发布的 Helm chart 已经可用。

## 成本估算，而非支出上限

新部署 YAML 中没有必需的 `budget` 字段。在计划模式下检查可选的估算成本上限：

```sh
owcluster deploy azure up --config staging-deploy.yaml --plan-only \
  --max-estimated-cost-usd 100
```

CLI 查询所选资源的提供商零售目录，并保存单独的 `cost-estimate.json`，包含时间戳、来源、数量、缺失价格、计划小时数和上限结果。估算涵盖建模的固定基础设施加上明确的额度；模型使用量、可变流量/存储/请求、税费、折扣和未建模资源不是账单预测或硬性上限。如果建模价格不完整或超过上限，上限检查会失败。未设置上限时，未知价格保持可见，而不会变成零或通过预算声明。该选项需要 `--plan-only`。

报价 30 分钟后过期。重新运行计划模式以刷新同一冻结资源意图的报价；其审查摘要和原始操作不变。在新部署被接纳之前，过期或失败的报价检查需要重新进行计划审查。已分派的部署保留其原始批准用于恢复；价格过期绝不会导致替换/重建。估算在执行期间不会持续强制执行。云账单告警是独立的。早期实验性 YAML/原生 CLI 预算功能仅为兼容性行为。

## 可选试用过期

不设置 `trial` 时，工作负载不会自动过期。对于一次性数据：

```yaml
trial:
  expiresAfterHours: 6
  deleteData: true
```

这会启用独立的过期清理，并明确允许删除工作负载数据。它不是保证的成本上限；故障和保留的控制/审计资源仍可能产生费用。持久性破坏性拆除仍被拒绝，等待单独审查的数据保留工作流。

## UI、追踪存储和私有访问

`managementUI.port` 是操作员的回环 HTTPS 预览端口。CLI 推导出 `https://localhost:PORT`；内部浏览器来源/CSRF 检查保持严格。它输出端口转发命令和 CA 信息，不在 URL 中输出令牌。使用当前服务令牌登录。这不会为公司域名创建公共入口、DNS 或证书。现有入口用户可保留旧版显式来源；`owcluster management-ui enable --ingress-url https://manage.example.com` 选择它。不要同时组合显式入口来源和预览端口。

使用 `--keep-access` 保留 AWS SSM/Azure SSH 私有管理连接。原始 Kubernetes 端点/主机名/CA 仍通过回环路由验证。`connection.json` 记录 API 和已启用 UI 的连接说明。

在安装记录了其原始私有访问路由后，`--access-only --keep-access` 可重新打开该路由用于诊断，而不推进安装或替换资源。停止命令即可关闭路由。

对于安装主机无法访问 Key Vault 中数据库引导密钥的 Azure 操作员，`--database-password-file /private/database-password` 可提供同一数据库密码。该文件必须是大小受限的常规 UTF-8 文件，具有私有权限（Unix 上为 0600）。其内容不会在安装审查中打印或保存；数据库主机和 TLS 检查保持不变。

UI 和录制相互独立，未配置时禁用。录制默认在执行 PostgreSQL 上使用自己的连接/Schema；由 `observability.databaseSecret` 选择的现有 Secret 可为独立数据库提供 `database-url` 和 `ca.crt`。该 Secret 必须在服务安装前暂存到所属命名空间。启用会在启动前初始化其 Schema。

```sh
owcluster management-ui enable --state ./deployment-state/installation --port 8444
owcluster management-ui disable --state ./deployment-state/installation
owcluster management-ui status --state ./deployment-state/installation
owcluster observability enable --state ./deployment-state/installation --retention-days 14
owcluster observability disable --state ./deployment-state/installation
owcluster observability status --state ./deployment-state/installation
```

这些命令将功能覆盖保存在安装器日志中，保留原始审查并验证集群/命名空间/Helm 身份。未知升级会被观察，绝不会重放。禁用录制会保留已存储数据；其保留工作器也会停止，直到录制恢复。执行状态、安全审计和独立 OTLP 导出器保持分离。UI 滚动更新需要重新登录。

对于单独签名的 API 证书，UI 可通过 `caSecret`/`caKey` 或 `--ca-secret`/`--ca-key` 选择公共 CA Secret/密钥。无覆盖时，它信任安装器生成的自签名 API 证书。UI 进程只获得公共信任材料；其 TLS sidecar 获得单独的私钥挂载。