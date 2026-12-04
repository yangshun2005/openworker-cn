# 部署参考文件

每个环境使用一个手写的 YAML：`staging-deploy.yaml`、`prod-deploy.yaml` 或任意文件名。账户/基础设施设置位于 `advanced` 下；无需单独的 setup-profile 或本地 values/installer JSON。CLI 会自行生成私有的 plan、values、凭据和恢复文件。切勿丢弃这些文件去重试不确定的操作。

| 模式 | 参考 | 当前状态 |
| --- | --- | --- |
| Azure | [azure/deployment.yaml](azure/deployment.yaml) | 实验性协调器；新的组合云资格认证待定 |
| AWS | [aws/deployment.yaml](aws/deployment.yaml) | 实验性协调器；新的组合云资格认证待定 |
| local-k8s | [local-k8s/deployment.yaml](local-k8s/deployment.yaml) | 现有本地 kind 集群；复用日志化安装器 |
| local-docker | 现有 `deploy/service/stack.mjs` / Compose 工作流 | 单 YAML CLI 编排尚在路线图中；命令拒绝执行任何操作 |
| remote-k8s | 需要现有集群 + 显式 kubeconfig/网络路由 | 路线图，待实现并在真实远程集群上测试 |

参考中的身份、镜像、版本和路径均为占位符，请替换。示例不授权资源开通，不提供真实镜像摘要，也不承诺支出上限。示例省略了 `trial`：默认不自动过期。仅用于一次性数据时，可选添加 `trial: {expiresAfterHours: 6, deleteData: true}`。

## Azure 和 AWS

```sh
owcluster deploy azure up --config azure/deployment.yaml --plan-only \
  --max-estimated-cost-usd 100
owcluster deploy aws up --config aws/deployment.yaml --plan-only
```

成本上限是可选的，仅用于 plan 阶段，检查的是估算值而非实际账单。建模价格未知时会失败。请审查价格时间戳、假设条件和排除的可变成本。审查完开通/授权包后，去掉 `--plan-only`。非交互式使用需要精确的 `--accept-plan` 和 `--accept-bootstrap` 摘要。添加 `--keep-access` 以保留私有管理路由，并使用生成的 `connection.json` 打开 UI。

在同一 YAML 中替换 `advanced.infrastructure` 的固定值和身份/资源引用。Azure 需要实际的订阅、安装器对象 ID（不是应用/客户端 ID）、现有的工作负载/控制组、Entra 管理员组、SSH 公钥、操作员 IPv4、AKS/Ubuntu 版本以及带版本的 Key Vault 密码引用。文档中的 IPv4 和镜像摘要均为虚构。Key Vault 使用 RBAC 和 ARM 部署访问权限。工作负载/控制前提条件和清理镜像必须存在。私钥保留在本地；如有需要，选择 `advanced.azure.sshPrivateKeyFile`。

AWS 需要实际的账户/配置文件、安装器 ARN、区域/可用区、已审查的版本/附加组件、带版本的 S3 清理包/校验和，以及用于可选 SSM 桥接的区域 ARM64 AMI。替换虚构的 AMI 和清理对象引用。使用匹配的已审查身份作用域和当前区域预检。

将 `advanced.release` 设置为由 `up/package.py` 生成的发布清单：AWS 用 ARM64，Azure 用 AMD64，如启用则包含 UI 镜像。发布清单是生成的构建产物，不是另一份手写的环境配置。版本和包分发仍需通过资格认证；仅凭 CLI 登录并不代表有权限开通资源。使用指定的环境变量导出模型密钥，或使用文件引用。部署 YAML 中不得包含任何密钥值。

[安装器详情](../up/README.md) 说明了当前前提条件、定价范围、试用数据删除、私有访问和模式限制。

## 现有本地 Kubernetes

本地和远程 Kubernetes 都需要一个已运行的集群、可用的 kubeconfig/context、权限和网络访问。当前 `local-k8s` 仅对显式的 `kind-*` context 和专用的 `ow-service-m4-*` 命名空间通过资格认证。它不会从 SSH 机器创建 Kubernetes，也不会安装数据库。

编辑那份本地 YAML：kubeconfig/context/namespace、服务/运行器/UI 镜像摘要、chart 路径、模型/提供商引用、现有 OpenShell 坐标，以及现有 PostgreSQL URL 引用 + 公共 CA 文件。数据库连接会验证 TLS；凭据和模型密钥仅在 plan 批准后私下读取。Kubernetes 必须能访问 PostgreSQL 并拉取/使用这些镜像。`scripted` 是本地测试夹具选项，不能替代真实提供商的资格认证。

```sh
owcluster deploy local-k8s plan --config local-k8s/deployment.yaml --state .ows/local
owcluster deploy local-k8s up --config local-k8s/deployment.yaml --state .ows/local \
  --accept-plan PLAN_DIGEST
owcluster deploy local-k8s status --state .ows/local
owcluster management-ui status --state .ows/local/installation
```

使用 plan 打印的实际摘要。共享安装器会检查集群和命名空间身份、OpenShell 兼容性/存储/网络前提条件以及原始 Helm 记录。`advanced.openshell.mode: existing` 复用指定的安装；`install` 接受已审查的固定归档和内联 `values`，由 CLI 在内部物化。它绝不会静默升级客户管理的 OpenShell。现有安装器强制执行其固定的归档/镜像要求。安装就绪并不代表会运行新的沙箱/模型。

CLI 生成私有 API 证书，并将 `managementUI.port` 映射到回环预览。请保留并信任该 CA；不要禁用 TLS 验证。在 YAML 中设置 UI/录制偏好，或使用独立的功能命令。原生的底层 `owcluster deploy local` / `deploy cluster` 仍作为现有日志的兼容接口保留；新示例使用 `local-k8s`。

新的 `local-docker` 和 `remote-k8s` 命令名称可被发现，但会报告 `phase: roadmap`、返回失败且不创建任何资源。不得将其用作部署成功或通过资格认证的证明。Docker 现有的独立脚本仍然可用，待完整的单文件 CLI 适配器完成。