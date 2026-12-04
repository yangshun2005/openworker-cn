# 计划内 Worker 关停

排空由 harness 负责；替换由 Kubernetes 或其他 supervisor 负责。本文针对服务端 Worker，不涉及 Desktop agent 循环，也不涉及撤离同时运行 OpenShell 沙箱及其卷的主机。

## 约定

首次 SIGTERM/Ctrl-C 请求排空。停止接受新会话认领、排队中的后续轮次以及审批/问题恢复。已在进行中的准入可以完成，之后才进入**确认**：一个独占屏障等待这些准入的共享准入守卫。CLI 在该边界之后打印确认；这不代表所有工具都已结束。

已在运行的轮次按现有策略继续执行模型/工具步骤，直到完成或挂起。租约持续续期，主动取消仍然优先。待处理的交互和已接受的响应保持持久化，供另一个兼容 Worker 使用。排空不等待人工，也不等待无限补充的队列。

执行稳定后，正常清理释放所有权。排空超时时，使用现有的中断/未知效果恢复流程，并以明确诊断信息非零退出。第二次信号请求立即中断。DB、租约和运行时故障也会中断，不等待排空截止时间。绝不因为旧 Worker 退出就重试结果不确定的工具。

```sh
openworker-server-reference --config /private/reference.json worker \
  --node worker-a --slots 2 \
  --drain-timeout-seconds 300 --shutdown-timeout-seconds 45
```

排空时限：1–3600 秒；清理：1–120 秒。默认 300 秒和 45 秒。排空计时包含等待准入确认。不配合的原生工具无法在进程内安全强制停止；supervisor 仍是最终终止边界。强制杀死后仍需要持久化恢复。

受信任的 Rust 服务端主机使用 `openworker_store_postgres::worker::Drain` 和增量接口 `Worker::run_with_drain(drain, abort_token, timeout)`。一次性句柄提供 `request`、`is_requested`、`acknowledged` 和 `is_acknowledged`。将确认与 Worker 结果做竞速：失败可能未确认就退出。现有 `Worker::run(shutdown_token)` 保留立即停止语义。不引入远程排空路由，也不改变高层 Harness SDK 协议。

遥测：请求排空后，对外公布的新工作容量变为零；已占用槽位仍然可见，`openworker.worker.draining=1` 标记确认。心跳持续到退出（5 秒上报间隔）。如果没有替换实例，计划内的容量损失仍可能合理触发告警。

## Supervisor

Helm 传入显式超时，并要求终止宽限期至少为 `drain + cleanup + 15s`，默认 360 秒。RollingUpdate 使用 `maxUnavailable: 0`、`maxSurge: 1`。本地参考启动器使用相同的 300/45/15 预算，替换了此前 35 秒的 Worker 截止时间。API 保留独立的 HTTP/SSE 关停；客户端重连并重放持久化事件。其他 supervisor 应配置兼容的预算。

Pod 就绪不能证明具备兼容的执行容量。Chart 有 API 就绪检查，但没有全面的 Worker/模型/OpenShell 就绪探针。退役旧池前，用金丝雀和容量验证兼容的替换池。RollingUpdate 限制不保证 agent 执行不中断。此功能不排空 Kubernetes 节点，也不迁移 OpenShell 工作区/PVC。

## 版本固定会话

执行身份固定 coworker bundle、策略和 runner。原生 registry 会话还固定主机可执行文件。即使 DB Schema/协议匹配，新的原生二进制也可能有意与现有会话不兼容。

为旧会话保留旧的兼容 Worker 池，将新会话发送到新身份。旧排队工作/审批仍存在时，不要移除所有旧 Worker。仅当另一个兼容副本能处理剩余工作时，才排空副本。恢复旧池可以恢复其旧会话，但不会使其与新会话兼容。绝不要改写身份/绑定摘要来强行兼容。

透明迁移/重新审批需要单独设计。本切片不削弱固定，不迁移存储 Schema，不承诺任意二进制回滚，也不认证完整的 Kubernetes 升级。

## 验证

并排发布、退役诊断和创建回滚，参见[版本感知部署](UPGRADES.md)。仅排空不会迁移会话。

五个真实 Linux/PG 进程用例覆盖：当前执行跨租约续期完成；排队后续工作保留；审批响应延迟与主动取消；截止时间/未知效果不重放；排空期间 DB 丢失；混合原生身份并保留基线池。两个屏障单元覆盖进行中的准入和确认前超时。独立的 HTTP/OpenShell 资格测试演练实际服务端 SIGTERM、挂起审批、API/Worker 替换、远程工具、SSE 和构建产物。

```sh
# harness/; OW_PG_TEST_URL must identify an isolated local test database.
cargo test --locked -p openworker-store-postgres --features test-support \
  --test worker_recovery draining:: -- --include-ignored --test-threads=1
```

混合版本用例需将 `OW_BASELINE_WORKER` 设为保留的 `2a5c208` 测试可执行文件；未设置时该用例提前返回，不构成版本证据。将 `OW_CONCURRENCY_REPORT_DIR` 设为绝对私有证据目录。原生探针为脚本化且显式非沙箱，与真实 OpenShell 传输测试不同。仅清理自有测试资源；Task Desk 不变。