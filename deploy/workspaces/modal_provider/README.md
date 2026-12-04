# Modal 工作区提供程序

每个工作区使用一个 Modal Sandbox，每个项目使用一个 Modal v2 Volume。共享同一工作区的会话共用一个 sandbox。给审查者分配独立工作区并传入构建者的数据 ID，会在第二个 sandbox 中挂载同一卷。文件写入和编辑在服务返回成功前提交。sandbox 在下一次文件操作前重新加载其挂载。

## 运行服务

在目标环境中使用专用的 Modal App。运维人员可用 Modal Python SDK 创建一次空 App：

```python
import modal
modal.App.lookup("website-workspaces", environment_name="main", create_if_missing=True)
```

在 `deploy/workspaces` 下执行 `docker build --target modal-service -t ow-modal-workspaces .`。向**单个**服务实例提供以下设置：

| 设置 | 用途 |
| --- | --- |
| `MODAL_APP_NAME`、`MODAL_ENVIRONMENT` | 选择现有 App 和环境。 |
| `MODAL_TOKEN_ID`、`MODAL_TOKEN_SECRET` | 服务的运维人员凭据。sandbox 只接收其工作区 ID。 |
| `WORKSPACE_SERVICE_TOKEN` | 独立的随机服务 Bearer 令牌（至少 32 个字符）。 |
| `/state` | 持久目录，UID 65532 可写，用于存放 SQLite 数据和写入锁。每个注册保留一个存储。 |
| `/tls/tls.crt`、`/tls/tls.key` | 服务可读的服务器证书和私钥。使用与其 HTTPS 端点匹配的 SAN。 |
| `IDLE_SECONDS`、`MODAL_SANDBOX_SECONDS` | 最后一个会话分离后的空闲回收时间（默认 600 秒）和 Modal sandbox 生命周期（默认 3600 秒）。活跃会话可用其原始卷恢复到替换计算上。 |

服务监听 HTTPS 端口 8443。其运行时主机需要到该端点的私有路由。运维人员拥有该 App，并从密钥存储提供凭据。项目卷会一直保留，直到 App 显式删除数据。备份状态目录以便恢复。

## 注册并使用

将命名注册及其允许的应用程序主体添加到 OpenWorker 服务配置中。现有 Kubernetes 注册可在同一映射中共存。仍支持旧配置名 `kubernetes_workspaces`。每个配置中映射只使用一种拼写。

```json
{
  "workspace_services": {
    "websites": {
      "endpoint": "https://workspaces.example.internal",
      "tokenEnv": "WEBSITE_WORKSPACE_SERVICE_TOKEN",
      "caFile": "/etc/openworker/workspace-ca.crt"
    }
  },
  "workspace_grants": { "websites": ["website-builder"] }
}
```

现有 SDK 调用可直接用于此注册：

```ts
const sites = await service.workspaces.startProvider({ name: "websites" });
const project = await sites.getOrCreate({ key: authorizedProject.id });
const session = await builder.newSession({ workspaceId: project.workspaceId });
```

提供程序接受现有 `podProfile` 值 `small`（0.25 CPU，256 MiB）和 `medium`（0.5 CPU，512 MiB）。应用程序负责协调对共享数据的并发编辑。如果某次变更丢失确认，重试前先检查文件。

## 使用一次性注册测试

在 `OW_WORKSPACE_SERVICES` 中配置提供程序映射，使用一次性 PostgreSQL 数据库和空的应用状态目录，运行 [website-builder SDK 测试](../../../harness/typescript-sdk/examples/website-builder/README.md#reproduce-the-end-to-end-check)。设置 `IDLE_SECONDS=35`。使用测试与此验证器共享的全新屏障目录。使用同一 Modal 配置，与 Rust 测试并行运行验证器：

```sh
python modal_provider/verify_website_builder.py --state-dir "$WORKSPACE_STATE_DIR" \
  --barrier "$OW_WEBSITE_BARRIER" --evidence "$EVIDENCE_FILE"
```

验证器在两种审查者模式下检查实际 sandbox ID 和卷标签、空闲回收以及 App 重启。运行结束后，停止测试工作区，通过服务删除其数据，并停止一次性 Modal App。