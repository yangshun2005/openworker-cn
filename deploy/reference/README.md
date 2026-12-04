# 本地部署参考

针对本地 PostgreSQL、兼容 S3 的 SeaweedFS 以及可选的 Grafana/LGTM，运行两个原生 harness API 和两个 worker。独立的只读 OpenWorker Console 使用 HTTP API，绝不使用 PostgreSQL。资格验证无需 AWS 账户、API 密钥或实时模型。

这是**单机开发/运维参考**，不是高可用集群。后端服务运行在 Docker Compose 中；harness 和 console 是原生主机进程。实际工具执行使用现有、单独配置的 Kubernetes/OpenShell 网关。不挂载 Docker socket、不使用特权容器、不启用无沙箱工具回退、不开放公网入口，也不改动 Desktop/stdio/SDK。

## 启动前

- Docker 及 Compose v2+；Node 20+；Rust 1.96。Linux/macOS 控制器配置。
- 一个合格的 OpenShell 0.1.3 Kubernetes 网关，具备持久化工作区、已验证的 TLS/mTLS 和不可变 Linux runner 镜像。请遵循[本地 Kubernetes 配置](../local/README.md)。显式保留其 kubeconfig；这些脚本绝不会更改默认上下文，也不会替你配置网关。
- 对应 Linux ELF runner 的绝对路径（即使在 Mac 上也是如此）。保持网关/镜像/runner 标识与你已验证的 harness 构建一致。
- 启用可选可观测性时约需 3–4 GiB 可用容器内存，外加固定镜像/数据的空间。Grafana/LGTM 是开发用捆绑包，不是我们推荐的生产拓扑。每个依赖保留其自身许可证。

所有主机绑定均为字面量 `127.0.0.1`。默认值：API 58181/58182，console 54340，PostgreSQL 55461，S3 58333，Grafana 53000，OTLP/HTTP 54318。独立的 Compose 网络将后端服务彼此隔离。仅发布 S3 的认证端口，不发布 SeaweedFS 的管理/filer 接口。不启用远程遥测导出或 eBPF 插桩。

## 启动

在仓库根目录运行。将 `connection.example.json` 复制/编辑到仓库外，填入你的网关端点、证书和固定的 runner/镜像。它包含路径，不包含私钥内容。不要使用占位镜像。

```sh
cargo build --locked --manifest-path harness/Cargo.toml -p openworker-server-reference
node deploy/reference/stack.mjs init .ow-stack /private/connection.json
node deploy/reference/stack.mjs up .ow-stack
node deploy/reference/stack.mjs run .ow-stack
```

`init` 拒绝已存在的状态目录；它绝不会替换凭据或现有部署。要省略遥测/Grafana，在 `init` 后追加 `--no-observability`。要运行另一个独立部署，使用新的私有状态路径和 `--port-offset 1000`（0–7000）。保留生成的部署清单和 Compose 环境文件；卷/项目标识与它们绑定。

`up` 创建后端服务，并将数据保留在项目作用域的命名卷中。`run` 显式安装当前 PG schema/可选扩展，启动 API/worker 和 console，并等待 API 就绪。如有需要，将 `OW_SERVER_BINARY` 设为绝对路径的替代原生构建。它管理自己的子进程句柄，而非任意 PID 文件。Ctrl-C/SIGTERM 仅停止其原生子进程；正常关闭有有界等待，然后终止剩余子进程。它不会静默重试失败的 agent 操作，也不会自动重启中毒的 worker。

Worker 关闭现在允许 300 秒排空和 45 秒清理，外加 15 秒余量；原生启动器在强制终止前等待该预算。API/console 保持各自的停止行为。参见[计划中的排空](DRAINING.md)，包括为何新的原生 worker 二进制不会自动兼容旧会话。

打开打印出的 console URL。其独立访问密钥位于 `.ow-stack/private/console-key`。Grafana 使用用户名 `admin` 和 `.ow-stack/private/grafana-password` 中生成的密码，**不是** `admin/admin`。使用密码管理器或在本地复制；切勿将任一密钥放入 URL、Issue 或提交中。API 密钥保留在服务端，与浏览器访问凭据不同。Console 使用 `private/observer-token`；`private/api-token` 是管理用途，保留给受信任的本地测试 CLI。`run` 幂等地配置注册表，不会恢复已撤销的凭据。对于在添加授权之前创建的状态目录，停止原生进程，启动后端服务，然后显式运行一次 `node deploy/reference/stack.mjs authorize .ow-stack`。这会保留现有会话/密钥，并将 console 切换为 observer。参见[角色、作用域和轮换](../../harness/server-reference/AUTHORIZATION.md)。要轮换已撤销的 console 密钥，停止 `run`，使用私有文件和新请求 ID 签发新的 observer，并将 `deployment.json` 的 `observer_request_id` 更新为该 ID，同时更新 `private/observer-token`/`observer-spec.json`。保持管理密钥独立。重启不会凭空创建替代密钥，也不会取消撤销旧密钥；匹配签发仅验证显式配置的记录。

## 首次真实本地演练

先停止 `run`。这会故意仅中断此部署拥有的原生进程和后端服务；切勿将其对准客户部署。

```sh
node deploy/reference/qualify.mjs .ow-stack
node deploy/reference/stack.mjs run .ow-stack
```

测试保留示例会话/构建产物和一个显式共享的资格验证沙箱以供检查。其模型是脚本化的，但工具、PostgreSQL、S3 字节、进程和网关都是真实的。它检查：

1. 崩溃两个 worker 并替换一个 API 后的待审批身份。
2. 通过存活节点审批、真实文件写入/读取和连续 SSE。
3. 部分流式上传保持待处理；跨 API 的精确重试/下载。
4. 认证 console 读取故障转移和拒绝变更。
5. PostgreSQL 中断、显式进程重连、S3 重启和保留字节。
6. 收集器离线时 agent 完成、可见的导出失败，然后通过认证 Grafana 查询真实指标/追踪/日志。
7. 完整的 Compose down/up，原始审批身份和构建产物校验和保留在命名卷中。

结果写入私有 `qualification.json`；日志写入私有 `logs/`。重新运行会添加新的测试会话，但复用原始环境回执；未知环境绝不会自动重建。共享沙箱仅用于这些互信夹具，不用于不同客户。测试运行期间不要审批或更改资格验证会话。

要提交自己的任务，使用现有的[参考客户端](../../harness/server-reference/README.md)，配合打印的 API 端口、API 令牌文件和 `qualification.json` 中的环境 ID。默认脚本化模型用于协议测试。实时使用需要刻意更改 `scripted`/`model` 并向 worker 提供提供商凭据；本地配置绝不会读取或导入现有的 OpenWorker 凭据。

## 可选 UI

**Console：** 会话、待审批/问题详情、最近对话、执行事件、构建产物元数据和认证下载。其会话目录有界/键集分页。“In this view”和“Need attention”统计已加载的会话，而非整个数据库。状态来自持久 API；遥测中断不会抹去待处理决策。UI 没有审批/取消/删除控件。请使用你的应用/CLI 执行这些操作。

**Grafana：** 预置的 `OpenWorker · Harness operations` 仪表板，以及用于 Tempo 追踪和 Loki 日志的 Explore。面板查询使用实测的 harness 操作、延迟、错误、上报的令牌/重试、策略/决策转换、恢复、未知影响和遥测健康。没有虚构的活跃会话仪表、审批等待计时器、总成本计算或成功工具重试。缺失样本仍为无数据，而非零；脚本化模型运行不上报令牌用量。持久逻辑轮次上下文在 worker 变更时保留关联的执行段；其他生命周期活动也通过假名哈希关联。参见[遥测配置和限制](../../harness/telemetry/README.md)和[可观测性指南](../../docs/harness/guides/observability.md)。

两个 UI 都是可选的。客户可以保留自己的 UI 和 OTel 后端。Console 是一个小型无构建 Node/浏览器应用，无框架/npm 运行时依赖；其[集成和安全指南](../../harness/console/README.md)说明了独立使用方式。Grafana 的管理员可以更改仪表板/设置；console 的 observer 无法修改 harness 状态。

## 停止、重启、恢复

```sh
# 在 `run` 中按 Ctrl-C 停止原生进程，然后：
node deploy/reference/stack.mjs down .ow-stack
# 稍后，复用相同的状态和卷：
node deploy/reference/stack.mjs up .ow-stack
node deploy/reference/stack.mjs run .ow-stack
```

`down` 不传递 `--volumes`，也不删除密钥、数据或独立的 OpenShell 沙箱。不提供一刀切的 prune/reset 命令。命名卷是持久化，**不是备份**。将凭据和备份数据放在一起；在保留数据库的同时删除/重建密钥会破坏认证。

| 故障 | 运维响应 |
|---|---|
| API 消失 | Console 在转发字节前重试另一 API 的 GET。SSE 重连/协调；不重试变更。适时重启 `run`。 |
| Worker 崩溃 | 新 worker 化身在租约到期后认领并检查持久状态。待审批保留身份。已启动但无结果的影响为未知；切勿盲目重复。 |
| PostgreSQL 重启 | 现有连接可能中毒；PostgreSQL 就绪后停止/重启 `run`。不要轮换提交/控制 ID 来强制重试。 |
| 上传断开 | 检查同一构建产物 ID。恢复相同字节或协调其存储清单；切勿仅为修复上传投递而重跑生成工具。 |
| S3 不可用 | 元数据按记录保持待处理/就绪，但投递显式失败。恢复原始存储/凭据；无文件系统回退。 |
| 收集器/Grafana 宕机 | Agent 工作继续；`/readyz` 暴露本地遥测丢弃/导出计数器。丢失的遥测不可重放的审计。 |
| 浏览器/服务器重启 | 重新登录；选择持久会话。UI cookie 是进程本地的，八小时后过期。 |

备份/恢复、高可用/复制、滚动 schema 升级、保留/孤儿清理、租户配额和生产告警，刻意不通过重启此本地参考来解决。在协调策略下备份 PostgreSQL 和引用的构建产物对象；成功的进程重启测试不是备份恢复或多可用区测试。使用生产监督程序进行重启/退避和告警。

## 安全和生产边界

生成的 root/私有文件权限为 0700/0600。Compose 以只读方式挂载密钥文件；它们不是加密的 Kubernetes Secret 或 vault。数据库/S3/Grafana 密钥是本地测试凭据。S3 环境密钥从原生 worker 中省略，console 不继承运行时凭据。模型/工具沙箱密钥仍由 harness 的现有策略管理。

回环明文仅限于此本地参考。具有相同权限的主机本地进程和 Docker 管理员受信任。不要将这些服务绑定到 `0.0.0.0` 或通过公网隧道暴露。生产需要认证 TLS 入口、数据库/对象存储 TLS、外部密钥管理、租户隔离/准入策略以及经过测试的存储/IAM 规则。Console 的 bearer 现在是 API 强制执行的 observer 凭据；operator 和 administrator 凭据在 console 启动时被拒绝。API 会话作用域不会隔离有意共享的沙箱文件或网络访问。

原始会话内容是敏感运维数据。浏览器将其转义为文本并使用限制性 CSP；构建产物作为附件下载，绝不内联 HTML。遥测无内容且尽力而为，与持久审计分离。本本地测试不对原生 Windows 部署、真实 AWS IAM/STS/KMS 或物理多节点隔离作任何声明。

## 验证和上游参考

可选的当前状态仪表板和仅本地告警现在伴随运维遥测。参见[运维手册](OPERATIONS.md)，了解启用采样器、在不轮换密钥的情况下升级现有状态目录、阈值、第一响应行动和隔离故障演练。现有状态目录在使用新的 Compose 挂载前需要生成的运维 JSON。告警在本地静音；未配置外部通知。

```sh
node --test deploy/reference/stack.test.mjs harness/console/server.test.mjs
# 可选启动取消测试：后端服务已启动，原生 run 已停止。
OW_STACK_STARTUP_TEST_STATE=.ow-stack node --test deploy/reference/stack.test.mjs
# 在运行示例栈并单独安装 Playwright 的情况下：
node harness/console/browser-check.mjs .ow-stack
```

可选浏览器 QA 接受 `OW_PLAYWRIGHT_MODULE` 和 `OW_CHROMIUM_EXECUTABLE` 以使用现有安装；截图保留在私有状态中。它检查登录、真实会话/审批/事件显示、文件下载和移动端布局。运行时启动器不安装任何浏览器包。

固定选择/配置已对照上游源验证：
[Grafana 的本地 LGTM 参考](https://github.com/grafana/docker-otel-lgtm/tree/v0.36.0)、
[SeaweedFS mini](https://github.com/seaweedfs/seaweedfs/wiki/Quick-Start-with-weed-mini)、
[S3 凭据](https://github.com/seaweedfs/seaweedfs/wiki/S3-Credentials)。
摘要位于 `compose.yaml`。在你自己的部署中验证所选版本和资源限制。