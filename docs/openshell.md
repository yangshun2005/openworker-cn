# OpenShell — 在沙箱内运行 Agent 的命令

OpenWorker 可以在 [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) 沙箱内运行会话的 shell 命令和文件工具：每个 Agent 一个 Linux 容器，只持有会话的文件夹，不含你机器上的其他内容。Agent 循环、模型密钥和所有连接器都留在沙箱之外。Linux 和 Mac 均可用（Mac 需 Docker Desktop，沙箱在 Docker 的 Linux VM 内运行，访问你的文件夹）。

以下特性在设计上即成立，无需任何配置：

- **文件：仅限会话的文件夹。** 沙箱只能看到会话被授予的文件夹，路径相同，读写权限与会话一致。你主目录的其余部分——`.ssh`、`.aws`、浏览器配置、文档、OpenWorker 自身状态及其 API token——都不在其中。
- **网络：仅限允许列表。** 默认允许包仓库和代码托管站点；其他主机一律拒绝。
- **密钥不存在，而非被拒绝。** 沙箱内没有任何密钥。落入沙箱命令的提示注入，落进的是一个空盒子。
- **边界由容器强制执行，而非模型。** 命令启动的每个进程都继承该边界；OpenShell 不可用时，会话会被拒绝，而不是以开放模式运行。
- **每个工具结果都标明产生它的模式。** 强制执行级别记录在每个工具调用事件和审计日志中。
- **在你选择之前，一切不变。** 桌面应用一直直接运行命令；直到你为机器开启 OpenShell 才改变。

## 整体结构

```text
 your machine
 ┌─────────────────────────────────────────┐      ┌──────────────────────────────────────────┐
 │ OpenWorker (desktop app or local server)│      │ OpenShell sandbox — one per agent        │
 │                                         │      │ (Linux container from a pinned image)    │
 │  agent loop · approvals · audit         │      │                                          │
 │  model keys · connectors · policy       │ exec │  tool runner  ── shell, file tools       │
 │  tool definitions ─────────────────────────────►  (standard library only, read-only mount)│
 │                                         │stream│                                          │
 │  OpenShell provider                     │      │  session folders, same paths, rw / ro    │
 │   renders the policy, create / delete ──┼──┐   │  network: the allow list, nothing else   │
 │                                         │  │   │  no keys, no home folder, no state dir   │
 └─────────────────────────────────────────┘  │   └──────────────────────────────────────────┘
                                              ▼
 ┌─────────────────────────────────────────────────────────────────────────────────────────┐
 │ OpenShell gateway  — creates the sandbox, applies the policy (Landlock, seccomp,         │
 │ network), carries the exec stream, writes its own OCSF audit log                        │
 └─────────────────────────────────────────────────────────────────────────────────────────┘
```

OpenWorker 按原样使用 OpenShell。它为每个 Agent 从固定基础镜像创建沙箱，策略由 OpenWorker 根据会话渲染：文件夹、所属用户、网络配置。沙箱内运行 OpenWorker 的 **tool runner**——一个小型标准库程序，承载 Agent 的 shell 和文件工具。桌面应用或本地服务器通过 OpenShell 自身的 exec 流与之通信；不开放端口，不做转发。工具*定义*留在 OpenWorker 中；只有*执行*进入沙箱，返回的一切都按数据处理。

## 所需条件

- Linux 机器，或装有 Docker Desktop 的 Mac。
- Docker 或 Podman。
- OpenShell 0.1.2（OpenWorker 测试所用版本）。
- Mac 上：在 Docker Desktop 中开启主机网络（**Settings ▸ Resources ▸ Network ▸ Enable host networking**，然后 Apply & restart）。OpenShell 沙箱通过这种方式访问其网关；关闭时任何沙箱都无法启动。状态检查会提示它已关闭。

### 从 OpenShell 0.0.x 升级

OpenShell 0.1 无法覆盖安装 0.0.x，两者也无法互通。请先移除旧版本，参照 NVIDIA 的[升级指南](https://docs.nvidia.com/openshell/latest/upgrade/0-1-0)：删除其沙箱，卸载，然后执行下面的安装步骤。0.0.x 的网关设置文件对 0.1 无效；删除 `~/.config/openshell/gateway.toml`，以便安装时写入新文件。

## 安装

```bash
openworker machine sandbox status
openworker machine sandbox setup
```

`status` 列出缺失项。`setup` 在执行每项更改前先展示并询问：保持网关在你注销后继续运行（`linger`，需要 `sudo`，且最先执行——NVIDIA 的安装程序通过你用户的 systemd 管理器启动网关，而在 WSL 或无头机器上，该管理器只有在开启 linger 后才运行）、运行 NVIDIA 安装程序安装固定版本的 OpenShell、在网关配置中允许 bind mount（你的文件夹正是以此进入沙箱）、将机器设为使用 OpenShell，并下载沙箱所用的基础镜像。

基础镜像约 5 GB，只需下载一次。下载完成前，Settings ▸ Sandbox 中 OpenShell 显示为 **needs download**，会话也会以相同消息被拒绝，而不是卡在下载上。`setup` 和应用内安装使用 Docker 自身的进度下载；对应命令即对拒绝消息中所述镜像执行 `docker pull`。

在应用中，Settings ▸ Sandbox 会显示 OpenShell 及 **Set up** 按钮，直到就绪。安装有三行：**Docker Desktop is running** 和 **OpenShell is installed** 需你自行处理（各自说明做法并附链接；应用不安装这两者），以及 **Set up OpenShell for OpenWorker**，由应用完成：允许 bind mount、带进度下载基础镜像、将机器设为使用 OpenShell。每行完成时打勾。选择沙箱类型后才会出现网络选项和共享凭据。OpenShell 暂不支持 Windows。

该设置按机器生效，位于 Settings ▸ Sandbox 或 `config.toml`：

```toml
sandbox_provider = "openshell"      # or "direct": commands run in the OpenWorker process
sandbox_network_profile = "allowlist"  # or "open" (any site; files still confined)
sandbox_network_hosts = ["github.com:443", "pypi.org:443"]  # the sites you ticked; none by default
```

项目自身的配置无法更改它。当机器设为 OpenShell 而 OpenShell 不可用（未安装、未运行、bind mount 关闭）时，会话会被**拒绝**并说明原因，边界丢失绝不会悄无声息。无头机器（`openworker up`，见[远程机器](remote-machines.md)）在 OpenShell 已安装并运行时自动使用它，不得不在无保护模式下运行时发出醒目警告。

## 沙箱获得的内容

- 会话的文件夹以 bind mount 挂载在相同的绝对路径，会话中只读的文件夹也保持只读。
- tool runner 以只读挂载提供，绝不烘焙进镜像，作为沙箱主命令启动，与沙箱同生命周期。
- 策略强制要求 Landlock：没有 Landlock 的内核会拒绝运行，而不是以开放模式运行。
- 下述网络配置。不附加任何 OpenShell 凭据提供程序。

向运行中的会话添加文件夹时，沙箱会以新文件夹重建（OpenShell 沙箱创建时文件系统规则即固定）。Shell 状态会丢失；Agent 会被告知。

## 网络允许列表

使用 OpenShell 时只有一个选择：

- **仅允许你指定的站点**（`allowlist`，默认）：在你于 **Choose sites…** 下勾选站点前，什么都不允许。列表提供代码托管（GitHub、GitLab）、包仓库（PyPI、npm、crates.io、Go proxy）和搜索 API（Brave、Tavily、DuckDuckGo），各有勾选框，也可添加任意站点。

**Allow everything** 在 OpenShell 下不可用。其策略必须逐一列出站点，因此设为该选项的会话不会启动并会说明原因。

凭据条目（见下文）也会放行其工具所需的站点。

协作者的 **web search** 和 **web fetch** 工具在 OpenWorker 应用内运行，不在沙箱中，遵循同一列表。不在列表中的站点会先询问你；卡片提供一次、本会话或 **Always allow**（将站点加入列表）。完全访问（无审批）时则直接拒绝抓取。"This session" 和 "Always allow" 也会立即为会话的命令开放该站点：运行中的沙箱无需重启即可接受新条目。"Once" 仅限那一次 web 调用。连接器和 MCP 服务器不受该列表约束；各自有独立审批。

命令需要不在列表中的站点时，会在沙箱内失败。协作者随后可向你申请该站点：卡片会列出站点名、协作者的理由，并说明沙箱是否确实阻止了它。你可选择 **Allow for this session**、**Always allow** 或 **Deny**；站点会为运行中的会话开放，无需重启。协作者会被告知命令运行期间沙箱阻止了哪些站点，以便申请正确的站点。完全访问（无审批）时协作者无法申请；请自行在 Settings ▸ Sandbox 中添加。

会话的 **Access** 部分列出其站点。仅为本会话允许的标记为 **Session only**；可在那里撤销，或为会话再允许一个。来自 Settings 的站点在 Settings ▸ Sandbox 中修改。会话站点随会话结束。

OpenShell 在容器内强制执行该列表。

## 有意共享凭据

默认情况下沙箱没有任何你的登录信息，这也意味着通过 SSH 的 `git push` 没有可用的凭据。Settings ▸ Sandbox ▸ **Explicit config and keys exposed to Agent** 仅列出你添加的内容，各有开关；添加前不会复制任何东西。**Add… ▸ A CLI's login** 提供以下条目，并标记在本机是否找到：

| 条目 | 复制自 | 类型 | 允许 Agent | 加入允许列表的主机 |
|---|---|---|---|---|
| SSH keys | `~/.ssh` | 文件夹，凭据 | 以你的身份通过 SSH 推送和拉取，并登录服务器 | `github.com:22`、`gitlab.com:22` |
| GitHub CLI | `~/.config/gh` | 文件夹，凭据 | 以你的身份操作 Pull Request、Issue 和发布版本 | `api.github.com:443`、`github.com:443` |
| AWS profiles | `~/.aws/config` | 文件，配置 | 区域和配置文件名，不含密钥 | `*.amazonaws.com:443` |
| AWS credentials | `~/.aws/credentials` | 文件，凭据 | 你的访问密钥 | `*.amazonaws.com:443` |
| kubectl | `~/.kube/config` | 文件，凭据 | 你的集群 | kubeconfig 中列出的服务器 |
| npm | `~/.npmrc` | 文件，凭据 | 安装和发布私有包 | `registry.npmjs.org:443` |
| Docker registries | `~/.docker/config.json` | 文件，凭据 | 用文件中保存的登录信息推送和拉取镜像（不含凭据助手保存的） | Docker Hub、`ghcr.io` |
| gcloud | `~/.config/gcloud` | 文件夹，凭据 | 你的 Google Cloud 账号和项目 | `*.googleapis.com:443`、`accounts.google.com:443` |
| Terraform Cloud | `~/.terraform.d/credentials.tfrc.json` | 文件，凭据 | 以你的身份在 Terraform Cloud 中运行和操作状态 | `app.terraform.io:443`、`registry.terraform.io:443`、`releases.hashicorp.com:443` |

每个条目还会设置其工具用于查找副本的变量（`GH_CONFIG_DIR`、`AWS_CONFIG_FILE`、`AWS_SHARED_CREDENTIALS_FILE`、`KUBECONFIG`、`NPM_CONFIG_USERCONFIG`、`DOCKER_CONFIG`、`CLOUDSDK_CONFIG`）。**Add… ▸ A file or folder** 可添加主目录下的其他内容：单个文件或整个文件夹，标记为*凭据*（内含密钥）或*配置*（主机名、配置文件、选项），并附其工具所需的主机。

启用的条目会被**复制**到沙箱启动时挂载的私有主目录中，仅所有者可访问，随沙箱删除；真实文件绝不会以写方式打开。副本位于 `~/.config/coworker/sandbox-runtime/` 下，绝不在 `/tmp` 下：NVIDIA 安装程序设置的网关使用私有 `/tmp`，无法挂载那里的文件夹。对于 `ssh`，副本的配置使内部的 `ssh` 和 `git` 使用复制的密钥和 known hosts，且不启用 agent。连接器始终在 OpenWorker 自身中运行，位于所有沙箱之外，使用各自的 token。

```toml
[[sandbox_credentials]]
name = "ssh"
enabled = true
```

## 安全模型

1. 沙箱内的 tool runner 不受信任：它不持有密钥，不做任何决定，返回的一切都按数据处理。
2. 沙箱只持有会话的文件夹，不含机器上的其他内容；密钥不存在，而非被拒绝。
3. 网络为允许列表，由 OpenShell 强制执行。
4. 审计记录来自边界之外：OpenWorker 的工具调用事件（含强制执行级别）加上 OpenShell 自身的 OCSF 日志。
5. OpenShell 不可用时，会话被拒绝，绝不以开放模式运行。

## 故障排查

- **"Sessions on this machine are refused"** — 机器设为 OpenShell 但当前不可用。运行 `openworker machine sandbox status` 查看原因；常见原因是网关未运行、不允许 bind mount，或基础镜像尚未下载。
- **"Update Docker Desktop: this version's Linux kernel has no Landlock"**（Mac）— OpenShell 需要 Landlock，较旧的 Docker Desktop 内核未启用它（engine 28.0.4、kernel 6.10 没有；engine 29.8、kernel 7.0 有）。更新 Docker Desktop 后重试。基础镜像下载完成后，安装程序会直接检查 Docker 的内核。
- **"The sandbox base image is not downloaded yet"** — 一次性的 5 GB 下载尚未完成。运行 `openworker machine sandbox setup` 并接受下载，或执行消息中的 `docker pull` 命令；然后重新启动会话。
- **站点被拒绝** — 未勾选；在 **Choose sites…** 下勾选或添加，或添加主机包含该站点的凭据条目。
- **沙箱内 `git push` 提示权限被拒绝** — 未共享凭据。在 Settings ▸ Sandbox 中开启 `ssh`（或 `gh`）条目。