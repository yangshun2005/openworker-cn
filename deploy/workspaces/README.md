# Kubernetes workspace provider

命名 provider 会为每个活跃 workspace 创建一个计算 Pod，并为每个 data ID 创建一个 PVC。附加到同一 workspace 的多个会话共用同一个 Pod。使用同一 data ID 打开的第二个 workspace 会获得自己的 Pod，并挂载同一个 claim。会话关闭会释放该会话的访问权限。停止 workspace 会释放其 Pod，并保留项目数据供后续访问。

## 使用 Helm 安装注册

在此目录下构建两个目标。提供集群可访问的镜像仓库中的版本，或将镜像加载到本地节点。持久安装请使用不可变镜像。

```sh
docker build --target runner -t "$RUNNER_IMAGE" .
docker build --target service -t "$SERVICE_IMAGE" .
```

每个注册使用一对专用命名空间。控制器运行在控制命名空间中。其服务账号管理工作区 Pod 和 claim，并在工作负载命名空间中执行内置的文件辅助程序。工作区 Pod 以非 root 用户运行，且不携带服务账号令牌。请在集群中启用 Kubernetes NetworkPolicy 强制实施，以强制工作负载网络隔离。

安装前创建两个命名空间和两个 Secret。证书 SAN 必须覆盖 OpenWorker 运行时实际使用的端点。Bearer token 文件必须包含至少 32 个可打印字符，且末尾无换行符。两个 Secret 都应放在 Helm values 和发布历史之外。

```sh
kubectl create namespace websites-control
kubectl create namespace websites-pods
kubectl -n websites-control create secret generic workspace-auth --from-file=token="$TOKEN_FILE"
kubectl -n websites-control create secret tls workspace-tls --cert="$TLS_CERT" --key="$TLS_KEY"
```

对于本地 Kubernetes，从 `kubectl get nodes -L kubernetes.io/hostname` 中选择一个节点，并使用安装提供的本地存储类：

```sh
helm upgrade --install websites ./chart -n websites-control -f examples/local.yaml \
  --set-string placement.pinNode="$NODE_HOSTNAME" \
  --set-string images.controller="$SERVICE_IMAGE" --set-string images.runner="$RUNNER_IMAGE" --wait
```

对于使用 **EC2 worker 的标准 EKS**，使用同一 chart 并配合 [EKS values](examples/eks.yaml)。为单个控制器的 SQLite PVC 提供 EBS CSI 存储类，为项目 PVC 提供支持动态访问点供应的 EFS CSI 类。[示例存储类](examples/eks-storage.yaml)由运维人员管理。应用前请在副本中设置真实的 EFS 文件系统 ID。EFS 文件系统需要可达的挂载目标、worker 的 NFS 访问权限以及 CSI 驱动的 IAM 权限。提供至少两个具有不同主机名标签的可调度节点。控制器和 runner 镜像必须能被这些节点拉取。[EBS CSI 设置](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) · [EFS CSI 设置](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)

```sh
helm upgrade --install websites ./chart -n websites-control -f examples/eks.yaml \
  --set-string images.controller="$SERVICE_IMAGE" --set-string images.runner="$RUNNER_IMAGE" --wait
```

EKS 示例设置了 `placement.spreadSharedData`，使 Kubernetes 将共享同一 data ID 的新建 workspace 调度到不同节点。共享同一 workspace 的会话仍使用一个 Pod。同一数据上每个额外的活跃 workspace 需要另一个符合条件的节点。跨节点放置可选时使用 `false`。EFS 上的项目 PVC 大小是 Kubernetes 请求，不是每项目存储配额。

提供的服务是私有 ClusterIP。当 OpenWorker 在集群外运行时，请提供可通过私有网络访问的已认证 HTTPS 端点，或在试用时使用端口转发。目标集群中只运行 workspace 服务及其工作区 Pod。

卸载 chart 会保留其控制器状态 PVC、预创建的命名空间和工作区 PVC。针对保留状态重新安装时，设置 `metadata.existingClaim=controller-state` 并使用原始工作负载命名空间。永久移除时，先停止活跃 workspace，并通过 provider 删除其数据，再移除专用命名空间。对于 EFS，请根据驱动配置验证访问点和底层目录的清理。

早期的 `render.py` 安装程序仍然可用。

使用实现所选模式的存储驱动。`ReadWriteMany` 支持独立调度的 Pod 配合合适的共享文件系统。对于节点本地开发，选择 `data.accessMode=ReadWriteOnce` 并设置 `placement.pinNode`。这允许独立的工作区 Pod 在同一节点上挂载同一卷。`data.accessMode=ReadWriteOncePod` 或 `data.singleMount=true` 会以 `workspace_shared_mount_unsupported` 拒绝同一数据上的第二个活跃 workspace。多个会话仍可附加到第一个 workspace。

使用独立注册的独立名称和凭据运行安装程序。名为 `research-workspaces` 的第二个注册拥有自己的命名空间和元数据存储。请将控制器状态 PVC 与项目数据一起保护和备份。

## 配置 OpenWorker

将以下片段添加到 API、控制器和 worker 运行时配置中。在这些进程上安装相应的 bearer token 环境变量和 CA 文件。Rust 客户端要求 HTTPS 并禁用重定向。Provider 特定的应用选项用于选择运维支持的配置文件。

```json
{
  "kubernetes_workspaces": {
    "websites": {
      "endpoint": "https://workspaces.website-workspaces-control.svc",
      "tokenEnv": "WEBSITE_WORKSPACES_TOKEN",
      "caFile": "/etc/openworker/workspaces/ca.crt"
    },
    "research": {
      "endpoint": "https://workspaces.research-workspaces-control.svc",
      "tokenEnv": "RESEARCH_WORKSPACES_TOKEN",
      "caFile": "/etc/openworker/workspaces/ca.crt"
    }
  },
  "workspace_grants": {
    "websites": ["website-builder"],
    "research": ["research-app"]
  }
}
```

应用授权用户的项目访问权限并调用服务 SDK：

```ts
const workspaces = await service.workspaces.startProvider({ name: "websites" });
const build = await workspaces.getOrCreate({ key: project.id + "/builder" });
const main = await builder.newSession({ workspaceId: build.workspaceId });

// Share compute and files with the builder.
const peer = await reviewer.newSession({ workspaceId: build.workspaceId });

// Alternatively, give the reviewer independent compute and the same files.
const review = await workspaces.getOrCreate({
  key: project.id + "/reviewer", dataId: build.dataId, options: { podProfile: "medium" },
});
const separate = await reviewer.newSession({ workspaceId: review.workspaceId });
```

默认 workspace 支持带作用域的 list、read、write 和 edit 工具。关于托管开发服务器和按端口的私有 URL，请参阅 [Node.js ToolRunner 和预览指南](nodejs/README.md)。应用协调并发编辑。文件操作通过 Kubernetes exec 执行，使用固定的辅助命令和通过 stdin 传入的 JSON 请求。回复丢失会导致结果不确定。再次编辑前请检查文件。

## 恢复与清理

项目键、data ID、计算 ID、附件、待删除项和 Kubernetes UID 固定记录存储在控制器状态 PVC 上的 SQLite 中。控制器在调用 Kubernetes 之前记录创建意图。重复中断的打开操作会使用相同的资源名称。如果工作区 Pod 消失，打开或恢复它会在记录的 PVC 上启动替代 Pod。逻辑 workspace ID 在替换后仍然存在。先前绑定的 PVC 缺失或被替换需要运维人员处理。

最后一个会话分离后，显式调用 `stopWorkspace(workspaceId)` 或允许空闲超时释放计算。设置 chart 值 `idleSeconds` 进行配置（默认 600，零禁用自动回收）。在所有 workspace 停止后调用 `deleteData(dataId)` 删除 PVC。StorageClass 回收策略控制物理 PV 的处置。控制器在重启后恢复待删除项，并使用 UID 前置条件。移除 provider 的命名空间是破坏性卸载。

## 运行 Kubernetes 集成测试

使用两个一次性注册，工作负载命名空间为空，并准备一个一次性 PostgreSQL 数据库。将注册命名为 `ow-m4-websites` 和 `ow-m4-research`。在第一个上启用共享挂载，在第二个上设置 `--single-mount`。验证器会在运行期间替换 websites 控制器和 builder Pod。

构建 TypeScript SDK 并为 Rust 测试进程导出以下变量：

- `OW_K8S_WORKSPACES` 指向一个 JSON 文件，其中包含上述注册映射中的 `websites` 和 `research` 对象。导出该文件中命名的 token 变量。
- `OW_K8S_BARRIER` 指向一个全新的空目录，SDK 测试和验证器均可写入。
- `OW_PG_TEST_URL` 选择一次性数据库。如果 Node 不在进程搜索路径中，请设置 `OW_NODE`。

在仓库根目录下，在一个终端中启动验证器：

```sh
python3 deploy/workspaces/verify_recovery.py --registration ow-m4-websites \
  --kubeconfig "$KUBECONFIG" --barrier "$OW_K8S_BARRIER" \
  --health-url "$WEBSITES_ENDPOINT/health" --ca "$CA_FILE" --evidence "$EVIDENCE_FILE"
```

在第二个终端中，运行 SDK 场景：

```sh
cd harness
cargo test --locked -p openworker-server-reference --features workspace-reference \
  --lib kubernetes_workspace_recovery -- --ignored --nocapture
```

要分别测试中断的供应、中断的删除和空闲回收，请在 SDK 场景完成后从仓库根目录运行 `python3 deploy/workspaces/verify_intents.py`。为该一次性注册设置 `M4_REGISTRATION=ow-m4-websites`、`M4_KUBECTL`、`M4_KUBECONFIG`、`M4_ENDPOINT`、`M4_TOKEN_FILE` 和 `M4_CA`。此检查会临时更改 Pod 配额和空闲超时，并在删除期间保留一个测试 PVC。它期望底层 StorageClass 回收已删除的卷。

[website builder 示例](../../harness/typescript-sdk/examples/website-builder/README.md)演练了两种 reviewer 模式、空闲回收后的应用重启以及独立的用户项目。

对于 EKS website-builder 测试，将试用发布的 `idleSeconds=35`，并在示例中的物理验证器命令中添加 `--eks-controller-namespace websites-control`。它会检查绑定的控制器 PV 的 EBS 驱动、每个项目 PV 的 EFS 驱动，以及 Alice 独立 workspace 的两个不同节点名称。同节点结果将导致资格验证失败。

[Modal workspace provider](modal_provider/README.md)使用 Modal Sandboxes 和 Volumes 提供相同的 workspace API。