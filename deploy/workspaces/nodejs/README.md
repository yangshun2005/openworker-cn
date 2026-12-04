# Node.js 工作区镜像与私有预览

从与运行时相同的 OpenWorker 修订版本，为集群架构构建 Linux `openworker` ToolRunner。将该可执行文件复制到临时构建上下文根目录，该上下文包含 `files.py`、`runner_call.py` 和本 `nodejs/` 目录。在该上下文中运行：

```sh
docker build -f nodejs/Dockerfile -t "$NODE_IMAGE" .
```

将镜像发布到你的 operator 镜像仓库，并配置其不可变摘要。预装的 Vite 脚手架无需下载包即可运行。项目卷挂载到 `/data`。依赖安装在 `/opt/starter/node_modules`，项目导入通过 `/node_modules` 可见。ToolRunner、Vite 二进制和脚手架属于只读镜像。临时文件和进程管理器套接字使用计算节点本地存储。应用专用镜像可基于此镜像派生，并在构建时安装其脚手架依赖。

从 `deploy/workspaces/gateway` 构建私有网关，运行 `docker build -t "$GATEWAY_IMAGE" .`。现有工作区 Helm chart 接受：

```yaml
imageProfiles:
  nodejs: registry.example.com/website-runner@sha256:REPLACE_WITH_IMAGE_DIGEST
preview:
  domain: preview.example.com
  gatewayImage: registry.example.com/workspace-preview@sha256:REPLACE_WITH_IMAGE_DIGEST
  serviceCASecret: workspace-service-ca
  tlsSecret: workspace-preview-tls
```

在控制器命名空间中创建引用的 Secret。第一个包含工作区服务的 `ca.crt`；其服务器证书必须覆盖 `workspaces.<namespace>.svc`。第二个包含网关服务器证书和密钥（`tls.crt` 和 `tls.key`），对你的应用连接的私有 TLS 端点有效。使用能强制执行所提供网络策略的 CNI。ClusterIP `workspace-preview` 服务所有工作区和所有预览端口。仅文件安装可以不设置预览和镜像配置。

## 打开并运行

```ts
const sites = await service.workspaces.startProvider({
  name: "websites",
  options: { imageProfile: "nodejs", podProfile: "medium", previewPortCount: 5 },
});
const site = await sites.getOrCreate({ key: authorizedProject.id });
const session = await builder.newSession({ workspaceId: site.workspaceId });
```

builder 发布版本必须从其第一方 `mcp-coding` 服务器选择 `process_start`、`process_status`、`process_logs` 和 `process_stop` 才能使用这些工具。使用 `exec vite --host 0.0.0.0 --port 5100 --strictPort` 启动开发服务器。后续工具调用使用返回的进程 ID。启动回复丢失意味着结果不确定。在再次发起启动前先检查正在运行的服务器。替换 Pod 拥有新的进程管理器：针对恢复的文件重新启动开发服务器。

`site.previews` 每个槽位包含一个 `{port, url, accessToken}`。零槽位（默认）省略此字段。请求 5 个槽位返回端口 5100–5104；最大为 15。在 `getOrCreate` 中传入 `options.previewPortCount` 可覆盖句柄默认值。重复兼容的打开返回相同槽位。对运行中的计算资源指定冲突的显式数量会失败。重新打开已停止的项目数据且未声明数量时，恢复其存储的数量。

## 浏览器与应用边界

应用后端负责用户/项目授权。为预览域配置通配符 DNS 和 TLS，以到达应用预览中继，该中继位于与其 API 不同的源。将完整工作区响应保留在服务端。浏览器仅接收每个槽位的 URL。为每个预览源设置应用认证；保持认证 Cookie 限定在主机范围内，并与生成页面的 API 权限隔离。

对每个 HTTP 请求或 WebSocket 升级：

1. 认证用户并授权访问项目和确切槽位。在升级时拒绝意外的浏览器源。
2. 通过共享私有 TLS 路由连接到 `workspace-preview`。将 HTTP Host（或 HTTP/2 authority）设置为存储 URL 中的槽位主机名。将 Authorization 设置为 Bearer 后跟其存储的 accessToken。转发相对路径、查询字符串和所需的 WebSocket 协议头。绝不接受客户端提供的上游目标，也绝不将浏览器凭据转发到工作区。
3. 流式传输响应或中继升级的 WebSocket。503 带 Retry-After 表示预览不可用，包括端口无监听时。410 表示句柄已过期。通过授权的 SDK 路径重新打开以获取新映射。无效凭据返回 403。

provider 为每个请求解析当前 Pod UID 和 IP，网关在 TCP 连接后重新检查物理目标。长连接会定期重新验证。工作区不会收到预览 bearer token 或认证 Cookie。即使逻辑工作区 ID 存活，Pod 替换也会轮换所有主机名和能力。仅向受信任的应用网络授予工作区服务和预览网关的访问权限。

## 验证一次性安装

使用一对新命名空间、固定摘要的 Node 配置、chart 的预览网关和一次性 Postgres 数据库。先构建 TypeScript SDK。按照 [website-builder 验证指南](../../../harness/typescript-sdk/examples/website-builder/README.md) 设置 `OW_WORKSPACE_SERVICES`、`OW_PG_TEST_URL` 以及 provider 映射中命名的 token。测试使用注册名 `websites`。在 macOS 上运行 Rust fixture 时，将 `OW_WORKSPACE_TEST_RUNNER` 设置为匹配的 Linux runner 身份文件。

将 `OW_PREVIEW_GATEWAY` 设置为转发到私有网关的 HTTPS 回环端口，将 `OW_PREVIEW_CA` 设置为其 CA 证书。浏览器验证器和 Rust 测试都必须看到 `OW_PREVIEW_BARRIER` 中相同的全新私有目录。检查点文件包含短期测试凭据。将其置于源代码管理之外。

1. 在 `OW_TEST_TLS_KEY` 和 `OW_TEST_TLS_CERT` 中为浏览器 fixture 提供一次性 TLS 密钥和证书。确保 Playwright 和 Chrome 可用；`OW_TEST_PLAYWRIGHT` 可指向已安装模块。从仓库根目录运行 `node deploy/workspaces/verify_browser_preview.mjs`。其回环测试中继使用示例项目认证。它检查实际的 Vite WebSocket 更新，并验证页面的时间原点在编辑后保持不变。
2. 从 `harness/` 运行 `cargo test --locked -p openworker-server-reference --features workspace-reference --lib workspace_preview_ports -- --ignored --nocapture`。
3. 在 `replace.json` 检查点，读取工作区 ID，移除注册前缀，仅删除工作负载命名空间中该试用工作区 Pod。等待其删除，然后在屏障目录中创建空的 `replace.ok` 文件。测试检查旧路由，并通过 SDK 执行停止、重新打开和删除。
4. 移除一次性安装，验证卷回收，并丢弃私有检查点目录。