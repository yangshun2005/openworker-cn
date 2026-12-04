# 本地备份与恢复

在允许工作运行之前，将 PostgreSQL 会话状态和已发布构建产物恢复到全新的隔离部署中。数据库恢复不会恢复沙箱文件，不能证明外部操作未发生，也不能隔离旧工作进程。本次演练不影响现有的线上 Task Desk 部署。

## 恢复模式

在服务器参考配置中设置 `"recovery_read_only": true`。默认值为 false，保持现有部署和 Desktop/SDK 行为不变。

- 已认证的会话快照、事件重放和构建产物读取正常工作。
- HTTP 变更操作返回 `503 {"error":"recovery_read_only"}`，包括任务、轮次、审批、取消、凭据变更和构建产物上传。客户端应停止发送变更操作，而非自动重试。
- Worker、环境创建和环境协调 CLI 命令在连接 PostgreSQL 之前即拒绝执行。API 检查跳过 provider 初始化，无需网关/模型凭据。`/readyz` 标识恢复模式；就绪意味着检查可用，不代表执行或沙箱健康。
- 受信任的凭据管理 CLI 命令仍可用于撤销或替换已恢复的密钥。此 API 防护不是 PostgreSQL 只读角色，也不能防御数据库管理员。

使用 Helm 时，设置 `config.recovery_read_only: true`、`worker.replicas: 0`，并移除 `secrets.model`。Chart 会拒绝活跃 worker/模型凭据，并省略 OpenShell 凭据挂载。还需使用独立的基础设施/网络隔离；该标志不是内核沙箱，也不是分布式部署隔离。

## 归档内容与限制

归档包含自定义格式的 PostgreSQL Schema 转储、对应的构建产物目录、每个已发布构建产物的不可变清单/分块对象，以及含字节数和 SHA-256 哈希的完成清单。仅当所有引用的已发布构建产物校验通过后，归档才有效。限制：转储 64 MiB，总计 128 MiB，目录条目 10,000 条。这是小型参考实现，不是大型备份引擎。缺失/损坏文件、重复键、路径穿越和符号链接均被拒绝。

待处理上传保持待处理；未发布的局部对象不会被复制或提升。仅恢复数据库不会使构建产物可用。已发布对象缺失会使备份失效，而非静默跳过该构建产物。

存储标识包括部署、桶、区域和逻辑端点。本次演练保留这些标识，将同一服务 DNS 名称解析到新的隔离存储。凭据重新生成。切勿仅为使下载可用而改写目录绑定；迁移到不同逻辑端点/桶需要单独的审计设计。

快照包含对话内容、授权、待处理命令、审计记录和凭据哈希。消息可能包含用户密钥。归档文件为私有但**未加密、未签名**：校验和检测损坏，不检测恶意清单替换。生产环境需要加密的异地存储、受信任的清单、访问控制和保留策略。部署/模型密钥、TLS 密钥、provider 注册、bundle 发布和沙箱卷有单独的恢复流程。

PostgreSQL `pg_dump` 在不停止客户端的情况下捕获一致快照。恢复使用 `pg_restore --single-transaction --exit-on-error --no-owner --no-privileges` 导入空数据库。转储可能执行源管理员选定的 SQL；仅接受受信任的备份。参见官方[转储](https://www.postgresql.org/docs/16/app-pgdump.html)和[恢复](https://www.postgresql.org/docs/16/app-pgrestore.html)文档。复制快照引用期间保留不可变的已发布对象；协调构建产物删除/保留与备份的关系。

## 运行本地演练

需要现有的本地 Task Desk Helm fixture 和显式 kind kubeconfig、本地 Docker Unix socket、Node 20.19+、支持 SigV4 的 curl 以及预先固定的镜像。不调用 AWS 或模型。此辅助脚本刻意限于该开发 fixture；它不是通用的客户备份命令。

```sh
docker exec -w /work/harness ow-harness-controls-runner-20261011 env CARGO_BUILD_JOBS=1 CARGO_TARGET_DIR=/build cargo build --locked -p openworker-server-reference
docker exec -w /work/harness ow-harness-controls-runner-20261011 env CARGO_BUILD_JOBS=1 CARGO_TARGET_DIR=/build cargo build --locked -p openworker-store-postgres --features test-support --bin pg-recovery-fixture
node --test deploy/recovery/backup.test.mjs deploy/helm/chart.test.mjs
node deploy/recovery/local.mjs
```

脚本读取源 Schema 并恢复到全新的 Docker 项目。三个带标签的合成领域 fixture 分别添加待处理审批、问题和不确定的已启动工具；第四个 fixture 是已撤销的密钥。这些仅通过 harness store 插入副本中。脚本备份该副本并恢复到第二个全新项目。不执行任何合成工具，也不修改原始会话。源 worker 全程保持在其原始数据库上。

数据库、对象存储和 API 使用仅内部 Docker 网络，不含模型/网关凭据、主机工作区挂载或 Docker socket。单独的 TLS 代理仅在 127.0.0.1 上发布临时端口。代理证书是本地 fixture 证书的副本，存储在归档之外。API、数据库和对象存储连接的 TLS/主机名验证保持开启。

私有证据位于 `.ow-recovery/<run-id>/` 下：原始转储、完成的原始/合格归档、预期快照、诊断信息和 `qualification.json`。失败的运行不会写入成功的合格报告。清理仅移除确切拥有的 Compose 项目/卷，绝不移除全局 Docker 数据或原始命名空间。私有归档/证据保留；切勿提交或发送密钥。

## 切换流程

1. 隔离旧部署：停止/撤销旧 API/worker/provider 访问，并检查已启动的外部操作。两个数据库不共享租约隔离；复制 owner epoch 无法阻止使用原始数据库的旧 worker。
2. 将已验证数据恢复到全新存储。保持 worker 为零、provider 凭据缺失、检查私有/只读。切勿覆盖活跃数据库或使用自动迁移掩盖版本不匹配。
3. 比较会话/轮次/交互 ID、策略摘要、事件游标、构建产物、凭据状态和命令回执。待处理决策保持待处理。对照其原始环境/系统协调未知影响，而非重放。
4. 重新应用快照以来的撤销、轮换和安全策略变更。否则旧备份可能复活已撤销的密钥。审查会话审批授权和已接受的控制；权限不是效果可安全重复的证据。
5. 单独恢复沙箱文件并验证原始 provider/对象标识。沙箱缺失会阻止执行；不要在同一会话背后替换为空白沙箱。数据库和卷快照可能代表不同时间点。
6. 经操作员审查后，有意启用执行、提供当前凭据、一次性切换客户端并监控。切勿同时运行原始和恢复的 worker。

快照之后完成的效果在恢复记录中可能显示为未启动。不承诺恰好一次执行和零数据丢失。外部幂等键、效果检查和操作员的切换决策仍然必要。本次演练不涵盖 PITR/WAL 归档、异地保留、沙箱卷恢复、跨版本升级或完整生产切换。领域 fixture 证明待处理决策可存活、已记录的已启动效果变为未知；它不声称能协调真实的外部效果。