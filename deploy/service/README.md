# 本地机器上的 OpenWorker 服务

在 Docker Compose 中运行 API、控制器、worker 和 PostgreSQL。`owcluster` 通过 HTTPS 连接，并向已有的 NVIDIA OpenShell 网关提交 agent。本参考文档用于本地集成测试，不安装 Kubernetes 或 OpenShell，也不是生产级高可用部署。

如需**无需 Kubernetes 或 OpenShell 网关**即可测试的示例，参见
[InspectionBuddy 本地开发](../../harness/examples/expertbuddy/README.md#try-it-locally--no-cluster)。
它通过托管 harness 进程运行应用，不安装本服务栈，也不涉及分布式执行边界。

原生 `owcluster deploy local` Kubernetes 安装器（包括固定版本 OpenShell 安装或复用已有网关）参见
[部署选项](../../docs/harness/guides/deployment.md)。

```text
owcluster / 应用 SDK
        │ HTTPS + bearer token；REST 请求和 SSE 事件
        ▼
TLS 入口 ── API ── PostgreSQL
                         ▲
                 控制器 + worker
                         │ 网关 mTLS
                         ▼
              Kubernetes 上的 NVIDIA OpenShell
                  沙箱化 ToolRunner
```

仅发布 HTTPS 端口，绑定主机回环地址。PostgreSQL 在私有 Docker 网络上使用 TLS。网关证书仅提供给控制器和 worker，API 不持有。控制器负责创建/删除环境。模型密钥仅挂载到 worker。运行时角色以非 root 用户运行，无 Docker socket。短生命周期的 root 安装器负责填充专用凭据卷。

## 前置条件

- Docker（含 Compose v2）、Node.js 20+、OpenSSL，以及仓库的 Rust 工具链（用于主机原生 CLI）。
- 可用的 OpenShell 网关，具备客户端 mTLS 凭据，**可从容器内**访问，且其 Kubernetes 节点上有固定版本的 runner 镜像。
- 匹配的 Linux `openworker` runner 二进制。它必须与 runner 镜像中的可执行文件及已安装工具包一致；任意镜像不够。
  参见 [OpenShell 设置](../../harness/server-reference/README.md)。

在 Docker Desktop 上，`host.docker.internal` 可访问主机。在 Linux Docker 上，执行角色已配置 `host-gateway`，但仅绑定 `127.0.0.1` 的主机监听器通常无法从桥接容器访问。请使用可从 Docker 访问的网关地址，并保留证书名称验证。不要为了连通而暴露未认证网关或关闭 TLS 验证。

## 构建

在仓库根目录执行：

```sh
cargo build --manifest-path harness/Cargo.toml --locked --release -p openworker-service-cli
docker build --target runtime -f deploy/service/Dockerfile -t openworker-service:local .
```

主机 CLI 为 `harness/target/release/owcluster`。镜像包含 Linux `owcluster`、服务可执行文件和运行时。基础镜像摘要和 Cargo lockfile 已固定；系统包下载仍使用发行版仓库。在目标架构上构建。本里程碑在 ARM64 上验证，未在 x86-64 上验证。

使用已构建的 **Linux** 二进制进行开发时，将 `owcluster`、`openworker-server-reference` 和 `openworker` 放入 `.ow-service-build/out/`，并使用 `--target prebuilt`。如需支持现有自动化，加入 `ows` 作为指向 `owcluster` 的符号链接。切勿将主机 macOS 二进制复制到该目录。Docker 构建上下文排除生成的状态和凭据。

## 配置与启动

将 [connection.example.json](connection.example.json) 复制到私有本地文件。提供网关端点、TLS 服务器名称、包含 `ca.crt`、`tls.crt`、`tls.key` 的证书目录、匹配的 runner 路径和镜像摘要。示例使用 `scripted: true`：以确定性模型输出和真实工具演练编排，无需模型密钥。

如需使用真实模型，设置 `scripted: false`，`modelProvider` 设为 `openai` 或 `anthropic`，`model` 设为可用模型 ID，`modelKeyFile` 指向仅包含**密钥本身**（而非环境变量赋值）的私有文件。该文件会被复制到本地私有状态和仅 worker 可用的卷。本安装器尚不支持自定义提供商端点或热凭据轮换。

```sh
node deploy/service/stack.mjs init .ow-service /absolute/connection.json openworker-service:local
node deploy/service/stack.mjs up .ow-service
harness/target/release/owcluster --config .ow-service/cli.json whoami
```

初始化会创建唯一的部署/服务 ID、本地 CA、短生命周期服务器证书、随机 PostgreSQL 密码，以及默认有效期一小时的 admin 引导令牌。令牌通过私有一次性任务安装，绝不通过未认证 API 调用。保持 `.ow-service/` 私有且不纳入版本控制。生成的 CLI 上下文固定服务身份和 CA，并存储令牌文件引用而非令牌本身。默认 URL：`https://localhost:58443`；可将其他端口作为 `init` 的最后一个参数传入。

`up` 等待容器和 PostgreSQL 就绪，但随后的 `whoami` 才是应用级就绪检查。若启动失败，使用 `status` 并仅查看本部署的容器日志。安装器在捕获的子进程输出可能包含凭据时会予以保留。不要将状态/配置文件粘贴到日志中。

## 部署并提交 agent

profile 和 agent 定义、提交、审批、提问和取消参见[部署选项](../../docs/harness/guides/deployment.md)。部署发布不可变的 JSON/YAML 定义，选择镜像中已安装的工具。它不上传原生代码或任意工具服务器。

默认包包含 `read_file`、`write_file` 和 `run_shell`。本里程碑中 OpenShell 工作区为 `/sandbox`，执行网络策略为 network-deny。绕过审批不会禁用沙箱策略。

可选的[会话与团队](../../docs/harness/guides/sessions.md)增加有界搜索/补丁/Git 和托管进程工具，开发镜像包含 Node、Python、Git 和 curl。它不改变此最小默认配置。本地真实模型演练发现仍存在回合预算、参数错误和跨回合进程生命周期缺口；**尚未通过长时运行编码验收**。

## 端到端验证

针对 scripted 部署和真实本地 OpenShell 网关：

```sh
node deploy/service/qualify.mjs .ow-service harness/target/release/owcluster
```

该脚本提交真实文件操作、应答审批/提问、拒绝错误的 TLS 信任和凭据、验证幂等冲突、重启 API/worker、在保留卷的情况下停止并启动整个栈、取消任务、关闭会话并删除其沙箱。通过后写入 `.ow-service/qualification.json`。它会重启本部署：请使用专用实例，而非共享工作服务。失败时保留证据和资源供检查；不会盲目重试不确定的工具操作或销毁数据库。

## 停止、恢复、移除

```sh
node deploy/service/stack.mjs status .ow-service
node deploy/service/stack.mjs down .ow-service
node deploy/service/stack.mjs up .ow-service
```

`down` 保留数据库/凭据卷和远程环境。镜像身份在初始化时固定；重新标记已变更的镜像不会静默升级现有部署。本里程碑无自动镜像升级命令。

销毁前，取消/结束运行、关闭会话，并使用 `owcluster` 显式删除每个环境。删除是异步的：使用**相同**键重复以观察结果，或使用 `environment get`。控制器仅派发一次删除；连接丢失后仅检查原对象状态。结果永久未知时需运维人员协调，而非发起新的删除请求。

```sh
owcluster --config .ow-service/cli.json environment list
node deploy/service/stack.mjs destroy .ow-service THE_EXACT_PRINTED_DEPLOYMENT_ID
```

仍有归属环境时销毁会被拒绝。它仅移除本 Compose 项目的容器/卷；OpenShell 和 Kubernetes 不受影响。本地状态目录和凭据保留，由运维人员自行处置。销毁开始后，部署身份无法针对空数据库重启。中断的销毁可用相同确切 ID 恢复。

服务令牌过期、版本化配置和 Kubernetes 池管理参见[部署选项](../../docs/harness/guides/deployment.md)。托管 SSO 后续提供。模型连接/密钥和 worker 槽位设置目前仍属部署配置。

云安装通过 `owcluster deploy cluster` 使用同一原生安装器。规划、守卫检查、镜像发布、私有 Secret 交接和恢复参见 [AWS 部署指南](../../docs/harness/guides/aws.md)。有界的 Oregon/Linux ARM64 [部署选项](../../docs/harness/guides/deployment.md)还演练了实际 Pod Identity/S3 传输和定时清理。其代理修复通过经审查的 chart 升级验证，而非全新最终 chart 的 AWS 安装。其他云配置和最终计费归属仍未确定。

可选的[持久化产物](../../harness/artifacts/README.md)使用 `/v1/sessions/:sid/artifacts`，命名空间/会话授权与服务其余部分一致。仅内容路径接受最大 64 MiB 并禁用代理请求缓冲；其他请求保留小 JSON 限制。客户入口必须保留这些边界和流式行为。令牌、AWS 凭据和产物存储位置绝不出现在模型输出或 coworker 包中。

可重复的 worker 故障、共享执行、清理和可观测性检查参见[部署选项](../../docs/harness/guides/deployment.md)。故障注入镜像仅用于验证，需要专用本地命名空间。