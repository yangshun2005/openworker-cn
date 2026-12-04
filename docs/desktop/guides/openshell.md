# NVIDIA OpenShell 集成

在 OpenShell 管理的容器沙箱中运行受支持的 agent 命令和文件工具。

OpenWorker 将 agent 循环、模型连接和审批保留在执行容器之外。它把受支持的工具工作发送到沙箱内的 runner，由沙箱施加文件系统和网络策略。

## 准备机器

使用受支持的 Linux 主机，或 Docker Desktop 正常工作的 Mac。Desktop App 的 **Settings → Sandbox** 页面在受支持时提供 OpenShell，并检查所需组件。

遵循你的 OpenWorker 构建提供的安装路径。OpenShell 网关、CLI 和策略格式必须兼容；不要依据无关的 SDK 部署指南混用不同发布版本。应用自身的检查和它报告的错误比猜测版本更有用。

在 macOS 上，安装可能需要 Docker Desktop 主机网络，以及 Docker 虚拟机中足够新的 Linux 内核。启用主机网络可能需要重启 Docker；请先等待其他容器工作完成。

## 设置 OpenShell

1. 在将运行工作的机器上打开 **Settings → Sandbox**。
2. 选择 OpenShell，按前置条件检查执行，并走完 **Set up** 流程。
3. 继续前先查看安装变更和镜像下载内容。为容器镜像和沙箱存储预留数 GB 空闲空间。
4. 选择任务所需的文件夹和网络访问权限。
5. 新建对话，验证沙箱指示器。

## 文件和工具的工作方式

OpenWorker 按预期的读/写权限，将会话选中的文件夹提供给工具 runner。其他主机文件不会自动出现。在普通主机 shell 中安装的包或服务器，不一定安装在容器内。

Shell 进程在 Linux 环境中执行。macOS 应用命令或 Windows 可执行文件不会因为控制器上可用就变成 Linux 程序。

网络策略限制容器的目标地址。Git 克隆、包安装或 Web 请求失败时，先检查所需主机，而不是一上来就授予不受限的互联网访问。

## 审批和连接器仍然生效

OpenShell 不替代 OpenWorker 的[审批审核器](approvals.md)。应用决定工具操作能否继续；执行边界限制被允许的命令能触及的范围。

服务连接器在工具沙箱之外运行。其账户权限和审批规则仍然重要。不要因为 shell 命令无法访问同一服务，就推断连接器被阻断。

## 安装失败时

检查容器运行时和网关是否在运行、所需网络是否启用、磁盘空间是否充足。先按应用报告的前置条件失败进行处理，再重试。主机前置条件仍缺失时，避免反复重建容器。

本页介绍 Desktop App 集成。部署 Harness SDK 服务集群是单独的[开发者工作流](https://openworker.com/docs/sdk/openshell/)。