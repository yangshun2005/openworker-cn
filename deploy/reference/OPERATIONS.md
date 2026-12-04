# 运维仪表盘与告警手册

这是原生服务器 harness 的可选本地 Grafana 参考。它不是新的产品 UI、审计存储、SLA 或生产监控部署。桌面端、stdio 和 Harness SDK 的默认行为保持不变。

## 启用

启用可观测性的新 `stack.mjs init` 部署会同时生成仪表盘和告警 JSON。两个 API 观测同一个 PostgreSQL Schema；查询取各新鲜副本的最大值，**而非求和**。本参考中两个 worker 各声明一个执行槽位。

已有状态目录必须显式升级；**不要重新初始化，也不要轮换其密钥**。构建新的服务器二进制。在已有的私有 `reference.json` 中添加以下字段，并为该数据库的所有 API/worker 副本选择一个非敏感的部署 ID：

```json
"telemetry": {
  "endpoint": "http://127.0.0.1:54318",
  "deployment": "my-local-harness"
},
"operational_metrics": {
  "sample_interval_seconds": 10,
  "stalled_after_seconds": 300,
  "recent_window_seconds": 300
}
```

使用你现有的 OTLP 端口，不一定是 54318。部署标识符为 1–64 个 ASCII 字母/数字/下划线/连字符。旧版 telemetry JSON 仍接受省略 deployment（默认为 `default`）；除非启用，否则它没有新的状态采样器。切勿在部署名称中放入客户身份或密钥。

```sh
# 在仓库根目录执行；2 = 预期总槽位数，不是 worker 数量。
node deploy/reference/operations.mjs .ow-stack my-local-harness 2
```

仅重启所拥有的参考可观测性服务（Compose 项目/环境/文件与 `stack.mjs` 使用的相同），或通过其认证的管理 API 重新加载 Grafana 的告警和仪表盘配置。普通的 Compose `up` 不会重新加载已在运行容器中变更的告警文件。在批准的维护窗口内重启 API/worker 进程以加载新二进制/配置。以上操作均无需更改 agent 的模型、权限或沙箱。

Grafana：使用现有的 localhost Grafana 端口，用户名 `admin`，密码在私有状态目录中。选择 **OpenWorker · DEPLOYMENT · Operations**。旧的 Harness 运维仪表盘仍可用，并聚合所有部署；新的运维仪表盘及其所有告警均按部署隔离。

生成器的 `build`/`write` 函数接受显式的预期槽位数、新鲜度、队列年龄、待处理时长、评估间隔和错误窗口。默认值：2 个槽位、45 秒新鲜度、120 秒队列年龄、60 秒待处理、10 秒评估、300 秒错误窗口。保持新鲜度长于采样/导出延迟，待处理周期短于近期错误/不确定转换窗口。

## 信号与操作

| 信号 / 告警 | 含义与首要响应 |
|---|---|
| 活跃会话 / 排队轮次 | 当前持久状态，不是总会话数或吞吐量。队列年龄包含停驻工作之后的后续项。增加 worker 前先检查兼容池容量。 |
| 待处理审批 / 问题 | 等待/可恢复会话上当前轮次未应答的交互。终态/已取消或旧轮次的交互不计入。通过应用/API 应答，切勿从 Grafana 应答。 |
| Worker 容量 / 占用槽位 | 新鲜声明的槽位，包括启动/排空占用。容量不能证明工具、OpenShell 或模型连接可用。缺失/崩溃的 worker 会超时老化；重启前检查其 supervisor 和租约状态。 |
| 可能停滞的运行 | 活跃轮次在配置间隔内无持久事件。等待/可恢复轮次被排除。合法的静默工具可能触发此告警；检查执行记录，而非自动取消或重试。 |
| 数据库观测器不可用 | 至少一个新鲜采样器丢失了自身有界连接/查询。这不能证明所有 API 连接都失败。检查 PG/TLS/查询延迟，修复后重启该采样器/API。 |
| 遥测缺失 / 状态过期 | 无新鲜采样器心跳 / 成功状态快照。队列和审批面板变为 **Unknown**，而非零。检查进程、数据库、收集器和网络。 |
| 近期不确定影响 | 包含未知影响的完成/恢复转换计数，不是调用次数或未解决影响总数。核对原始环境/外部系统。告警清除仅表示静默窗口，**不**表示该影响已可安全重试。 |
| 模型 / 工具错误 | 近期导出了错误时间戳的进程。即使首个错误也可在无计数器基线的情况下检测到。检查脱敏 trace 和持久结果；后续成功不会立即清除警告。 |
| 遥测丢弃 / 导出失败 | 本地丢失计数器的滚动增量。检查背压/TLS/收集器健康。初始采样或重置可能被遗漏；完全中断由心跳新鲜度覆盖。持久审计仍是权威来源。 |

任何告警都不会自动重试工具、应答审批、取消会话、扩缩池或重启进程。这些操作需要应用/运维策略，尤其是当工具可能已产生外部影响时。

## 故障与隐私边界

可选的 API 观测器使用独立连接，每个间隔执行一条只读聚合 SQL 语句，并沿用现有 DB 截止时间。执行行锁、载荷、ID 或原始错误均不会进入遥测。失败的连接不会被静默重开；心跳以不健康状态继续，直到重启。快照及其新鲜度时间戳原子入队，因此部分丢弃的采样不会显示为新鲜。遥测保持有界、非阻塞且尽力而为。

Worker 时间戳基于主机时钟；状态快照使用 PostgreSQL 时间。请同步时钟。资源 UUID 区分 worker 化身。崩溃后快速重启可能短暂同时计入新旧容量，直到旧心跳过期。根据你的拓扑设置阈值；这些是参考告警，不是可用性保证或公平调度的证明。

Grafana/Prometheus 可能持续导出或返回旧 gauge。查询使用**显式时间戳的值**，而不仅是采样是否存在。派生工作规则会抑制缺失值；单独的缺失/过期规则检测该情况。数据源/查询错误使用 Grafana 的显式 Error 状态。若 Grafana 本身宕机，它无法通知你：生产环境需要对监控系统进行独立监控。这些区分遵循 Grafana 关于[缺失序列](https://grafana.com/docs/grafana/latest/alerting/guides/missing-data/)和[No Data / Error 处理](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/)的文档。

此本地配置将**所拥有的参考 Grafana** 的通知策略替换为始终静音的仅回环占位符。它不发送邮件、Slack、PagerDuty 或外部 webhook。**不要**将该策略整体导入客户的 Grafana。将规则/仪表盘导入客户已认证的监控栈，并显式配置其联系人、值班归属、保留期、TLS、访问控制和通知测试。[Grafana 配置](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/file-provisioning/)。

## Kubernetes / 生产规模

现有 Helm Schema 接受相同的可选 telemetry/deployment 和 operational-metrics 设置。保持收集器端点为 HTTPS，在现有出口策略中放行，且不要将模型凭据挂载到 API 或可观测性组件中。不引入对 OpenShell chart 的依赖或更改。使用客户 Prometheus 时，保留带 `job`、`instance` 和 `openworker_deployment` 资源标签的 `target_info`（或有意调整查询）。

从小槽位限制开始；每个活跃槽位拥有一个运行时和 DB 连接，每个被插桩的 API 增加一个采样器连接。停驻的审批会释放 worker 槽位。沙箱共享/隔离仍是更高层的显式选择——不是监控决策。根据实测的模型延迟、工具 CPU/RAM、数据库延迟、队列年龄和沙箱成本来确定规模。早先的八会话/四槽位测试是正确性证据，**不是**吞吐量建议。在更大保留期/行数下，提高采样频率或 API 副本前先基准测试此聚合查询及其截止时间；本切片不添加汇总或保留/索引迁移。

## 重复本地故障鉴定

使用专用的本地 Grafana 参考和隔离的测试 PostgreSQL，切勿使用应用数据库。脚本使用允许列表中的新 `ow_ops_UUID` Schema；启动生产采样器函数和一个空闲生产 worker；并提供合成持久状态和合成模型/工具错误记录。它不调用模型、不启动沙箱，且绝不可执行工具。

```sh
cargo build --locked --manifest-path harness/Cargo.toml \
  -p openworker-server-reference --example operations_probe
# 在环境中安全提供 OW_PG_TEST_URL；要求回环 URL。
node deploy/reference/qualify-operations.mjs .ow-stack
```

演练检查副本去重、队列/停滞/未知转换、真实 worker 的 SIGKILL/重启、仅锁定自身 Schema 审计表导致的有界观测器查询超时、首个合成模型/工具错误、采样器数据缺失、Grafana 数据源损坏与恢复，以及无载荷的指标标签。它仅删除自身 Schema、停止所拥有的子进程、恢复数据源，并暂停已完成的实验告警。证据为 `operations-qualification.json`；仪表盘保留供检查，但**并未监控实时部署**。此专用参考中早先的鉴定规则会按其 fixture 部署身份移除。在将参考用于应用监控前，重新生成正常的部署文件。导出器慢速/中断/溢出行为和载荷隐私也有确定性 Rust 测试。

这不鉴定实时提供商故障、寻呼投递、HA Grafana、多 AZ 丢失、云基础设施、吞吐量或每个客户工具。