# 添加远程机器

在 VM 或另一台计算机上运行 agent，同时用 Desktop App 作为控制界面。

已加入的机器运行自己的 OpenWorker 进程，并在本地存储对话和文件。它连接回 Desktop App。你可以在那里开始工作、跟进对话，并在笔记本上处理审批请求。

<div class="app-screenshot screenshot-machines">

[![Machines 列出本机和已加入的机器，以及它们的连接状态和注册控制项。](images/machines.jpg)](images/machines.jpg)

</div>

*截图中的安装有两台离线测试机器。列出的机器必须在线，你才能开始或与其远程工作交互。*

## 准备机器

使用一台你控制的、受支持的 Linux 或 macOS 机器，确保有磁盘空间、网络访问和任务所需的工具。在该机器上安装无头 OpenWorker 程序：

```sh
curl -fsSL https://openworker.com/install.sh | sh
openworker machine status
```

安装程序会为该操作系统选择受支持的包，并说明任何 PATH 或前置条件步骤。此命令不会创建 VM 订阅或云账户；请单独准备并保护该机器。

## 让控制器可达

远程机器向你的 Desktop App 发起出站连接。它仍需要一条到应用监听地址的网络路径。应用通常使用回环地址，其他计算机无法直接访问。

在 **Settings → Machines → Add a machine…** 中，按可达性说明操作。SSH 反向隧道或正确配置的私有 VPN/tailnet 都是受支持的方式。使用卡片中显示的实际端口；不要假设它总是 8765。

<details>
<summary>示例：SSH 反向隧道</summary>

如果应用使用端口 8765，在你的桌面机上运行以下命令并保持运行：

```sh
ssh -N -o ServerAliveInterval=15 -R 8765:localhost:8765 you@your-machine
```

在远程机器上，转发的控制器出现在 `127.0.0.1:8765`。两端都要调整为你的应用显示的端口。任一台计算机休眠或重启时隧道可能中断；它不能替代持久连接。

对于私有 VPN，请遵循应用的可选监听说明并使用私有地址。不要仅仅为了让注册成功就把控制器直接暴露到公网。

</details>

## 注册机器

打开 **Add a machine…** 会创建一个短期有效、一次性的注册命令。在目标机器上运行该命令，并将显示的指纹与该机器上的 `openworker machine status` 核对。

```sh
openworker join http://127.0.0.1:8765/j/<one-time-token> --name=my-machine
```

上面的命令只是形式示例；请从你的应用中复制真实命令。在其有效期内，请将其视为凭据。不要把注册链接放进截图、源代码管理或 bug 报告。

卡片可能提供 **Provision with my model keys**。保持选中会将凭据复制到加入的机器，并加密到该机器的身份。仅当你信任该机器并希望它持有这些凭据时才选择。你也可以稍后配置访问权限。

## 授予模型和工具访问权限

远程 agent 使用远程机器的模型提供商。使用其 **Keys** 控件，或在 Settings 中选择该机器来管理那里可用的连接。在笔记本上更改密钥不会自动轮换已部署的副本；请检查远程部署状态。

连接器传输取决于能力。某些账户类型需要单独登录。参见[连接你的应用](connectors.md#on-another-machine)。

## 保持运行

在 Linux 机器上，服务命令会配置受支持的用户服务：

```sh
openworker machine service install
```

查看其说明以了解跨注销运行的方式。在 systemd 机器上，用户 lingering 可能需要管理员权限。同时保持任何 SSH 隧道或 VPN 路径可用。

已运行的远程 agent 可以在 Desktop App 关闭时继续工作。等待你审批的操作仍会暂停，直到你重新连接并响应。新的远程请求需要可用的连接。

下一步：[选择工作运行的位置](run-location.md)。