# 本地服务器测试环境资格验证

本目录记录专用的 `openworker-poc` kind 环境。它是实现/资格验证配置，不是生产部署包。版本固定在 `versions.env` 中；`kind.yaml` 固定节点镜像摘要。使用独立的 kubeconfig，绝不要用操作员的默认上下文。

前置条件：Docker Desktop，以及从官方发布版本获取、经校验和验证的 ARM64 kind/kubectl/Helm/OpenShell 二进制文件。Linux Rust 构建使用 `rust:1.96-bookworm@sha256:a339861ae23e9abb272cea45dfafde21760d2ce6577a70f8a926153677902663`。在初始 Mac 上，二进制文件/状态位于本仓库之外的同级 `.harness-tools`/`.harness-local` 目录中。这些目录包含本地密钥，不是要提交的构建产物。

```sh
export KUBECONFIG=/absolute/private/path/to/openworker-poc.kubeconfig
kind create cluster --config deploy/local/kind.yaml --kubeconfig "$KUBECONFIG"
kubectl apply --server-side -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.0/manifests/calico.yaml
kubectl apply --server-side -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v1.0.6/sandbox.yaml
# Verify CNI and controller readiness, then run the network policy probes.
helm upgrade --install openshell oci://ghcr.io/nvidia/openshell/helm-chart \
  --version 0.1.3 --namespace openshell --create-namespace \
  --values deploy/local/openshell-values.yaml
```

本地网关使用开发者主体、私有 ClusterIP 和 TLS。它不得通过 localhost 端口转发之外的途径暴露。客户部署需要自己的可信应用访问路径 / OpenShell 身份配置。禁用 OpenShell 的匿名厂商遥测，与计划中将测试环境 OTel 导出到客户采集器是两回事。

资格验证需要实际的入站/出站策略拒绝与允许测试、Landlock/seccomp 强制执行、工作区持久化、runner MCP 通信，以及观察到的断开/取消行为。仅有一个 Ready 的 Pod 是不够的。测量结果和限制见 `docs/harness/SERVER-HARNESS-JOURNAL.md`。

对于另一个隔离的 kind 测试集群，向网络探测传入独立的 kubeconfig 和明确的预期上下文：

```sh
KUBECONFIG=/absolute/private/path/to/server.kubeconfig \
OW_PROBE_CONTEXT=kind-ow-server-20261011 python3 deploy/local/probe-network.py
```

探测会拒绝非 kind/默认上下文不匹配的情况，以及已存在的探测命名空间。之后它只删除自己的 `ow-network-probe` 命名空间。


## Runner 与实时 MCP 探测

为 Linux ARM64 构建 `openworker-runtime`，将其 `openworker` 可执行文件复制/剥离到临时构建目录，然后用 `runner.Dockerfile` 构建，并通过 `kind load docker-image --name openworker-poc IMAGE` 加载。通过 OpenShell 使用 `sandbox-policy.yaml` 创建沙箱。示例 `openshell_probe` 接收 `OW_PROBE_ENDPOINT`、`OW_PROBE_CERTS`、`OW_PROBE_SANDBOX` 和可选的 `OW_PROBE_TLS_NAME`（用于端口转发的显式已验证证书名称）。它初始化 MCP、列出工具、写入一个公开标记并读回。凭据应放在私有本地文件/Secret 中，绝不要放在镜像构建上下文中。

`openshell_shared_probe` 使用相同的变量和两个独立的 MCP 流。它检查启动 ID 拒绝、断开后另一条流的存活、延迟文件效果、取消请求后的污染，以及内核/文件系统边界。它会有意在选定的资格验证沙箱内写入唯一命名的标记；绝不要将其指向应用工作区。

2026-10-11 实测：延迟的 shell 写入在**流断开后仍在继续**。将断开/取消视为可能仍在进行的副作用，而非沙箱范围的终止。本次运行中空闲 stdin 关闭返回了退出事件。这两个结果都不能证明任意后代进程或外部副作用已停止。请将这些保留为独立的连接关闭与工具结果观察。

OpenShell 0.1.3 CLI 注意事项：`gateway add --local` 在存在包管理的本地 TLS 凭据时会导入它们，即使指定网关已有复制的证书包。对于此私有 Kubernetes 测试，先注册，然后将该集群的客户端 TLS 证书包安装到任务本地网关目录。对照集群 Secret 验证其 CA 指纹，并保持主机名/证书验证启用。不要复制或替换操作员的默认网关配置。测试环境提供方应使用显式证书路径，而非 CLI 自动发现/导入。

本地网关目前使用开发者主体；这是明确的本地资格验证设置。客户端仍会验证 TLS 并出示其证书。不要将此身份模式复用于面向客户的网关。