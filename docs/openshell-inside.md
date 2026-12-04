# 在 OpenShell 沙箱中运行 OpenWorker

[OpenShell](https://github.com/NVIDIA/OpenShell) 是 NVIDIA 面向 agent 的沙箱运行时。本页介绍如何在 OpenShell 沙箱**内部**运行 OpenWorker CLI：coworker、它的工具以及它处理的文件都在沙箱中，OpenShell 决定它能访问什么。

这与[将 OpenShell 作为桌面应用的沙箱](openshell.md)不同：后者中 OpenWorker 运行在你的电脑上，只有它的命令在沙箱中运行。

已在 Mac 上用 Docker Desktop、OpenShell 0.1.2 测试。

## 前置条件

- OpenShell 0.1.2，且其网关正在运行（`openshell status` 显示 `Connected`）。
- Docker。在 Mac 上，需在 Docker Desktop 中开启主机网络（**Settings ▸ Resources ▸ Network ▸ Enable host networking**）。
- OpenAI 或 Anthropic 的模型 API 密钥。

## 1. 获取镜像

镜像包含 OpenWorker CLI 和常用开发工具：Python、Node、git、curl、ripgrep、`gh`、`uv`、`make` 和 C 编译器。

镜像以 `ghcr.io/andrewyng/openworker:latest` 发布，支持 Intel 和 ARM。无需预先下载：首次使用时 OpenShell 会自动拉取。

若要从本仓库的检出自行构建，并在下文用 `openworker:local` 替代该名称：

```bash
docker build -f packaging/openshell/Dockerfile -t openworker:local .
```

## 2. 将模型密钥交给 OpenShell

密钥由 OpenShell 保管。沙箱内 OpenWorker 只能看到占位符，OpenShell 仅在发往模型提供方的请求中放入真实密钥，其他地方都没有。

OpenAI：

```bash
openshell profile import -f packaging/openshell/providers/openworker-openai.yaml
export OPENAI_API_KEY=...        # your key
openshell provider create --name openworker-openai --type openworker-openai --from-existing
```

Anthropic 则在同样的三条命令中使用 `openworker-anthropic.yaml`、`ANTHROPIC_API_KEY` 和名称 `openworker-anthropic`。

只需执行一次。提供方会保留在你的网关上。

## 3. 运行任务

一条命令即可启动沙箱、运行任务并删除沙箱：

```bash
openshell sandbox create --from ghcr.io/andrewyng/openworker:latest \
    --provider openworker-openai --no-keep \
    -- openworker run --approval-mode bypass-approvals --prompt "Say hello"
```

答案会打印在终端中。`--` 之后的内容就是常规的 [`openworker run`](headless.md) 命令。

`--approval-mode bypass-approvals` 让 coworker 无需询问即可行动，这在此处是合理的，因为约束它的是沙箱。其他模式见 [`openworker run`](headless.md) 页面。

## 4. 处理你自己的文件

沙箱有自己的文件。把项目带进去，运行任务，再把结果取出来：

```bash
# A sandbox that stays up
openshell sandbox create --name work --from ghcr.io/andrewyng/openworker:latest \
    --provider openworker-openai --detach -- sleep infinity

# Copy the project in. It lands at /sandbox/my-project
openshell sandbox upload work ./my-project /sandbox

# Run a task in it
openshell sandbox exec -n work --workdir /sandbox/my-project \
    -- openworker run --approval-mode bypass-approvals --prompt "Fix the failing test"

# Copy a file, or the whole folder, back out
openshell sandbox download work /sandbox/my-project ./my-project-result

# Remove the sandbox when you are done
openshell sandbox delete work
```

## 选择 coworker

所有 coworker 共用同一镜像。用 `--coworker` 指定所需的那个：

```bash
openshell sandbox exec -n work --workdir /sandbox/my-project \
    -- openworker run --coworker code --prompt "Fix the failing test"
```

`cowork` 是默认值。未知 id 会终止运行，并列出镜像中可用的 id。

## 选择模型

添加 `--model provider:model`，例如 `--model openai:gpt-5.6-sol`。所附加的提供方必须匹配：只附加了 OpenAI 提供方的沙箱无法访问 Anthropic。

## 站点

沙箱只能访问 OpenShell 策略允许的内容。附加提供方后，仅限模型 API，别无其他。对任何其他站点的命令或网页抓取都会失败，coworker 会被告知沙箱已阻止该访问。

要允许某个站点，在你的电脑上执行：

```bash
openshell policy update work --add-endpoint pypi.org:443 --binary '/**' --wait
```

`--binary` 指定哪些程序可以使用该站点。`'/**'` 表示沙箱中的任何程序；指定某个程序（如 `/usr/bin/curl`）则仅限该程序。不要省略 `--binary`：否则 OpenShell 会添加一条不允许任何程序通过的规则。更改会在几秒内到达运行中的沙箱，无需重启。

当任务需要被阻止的站点且你在终端前时，coworker 会询问你并等待。问题中会给出站点名和这条命令。在另一个终端中，用 `openshell sandbox list` 得到的沙箱名执行它，然后回答已允许，coworker 会重试。回答"保持阻止"，它会在没有该站点的情况下完成。

使用 `--auto-answer` 或没有终端时，无人可问。coworker 会完成力所能及的部分，并在回答中说明哪个站点被阻止。以 `--no-keep` 启动的运行（第 3 步）结束后即消失，因此请在常驻沙箱（第 4 步）上允许该站点，然后重新运行任务。

OpenShell 还可以根据被阻止的请求起草这些规则，供你批准。这就是它的策略顾问；参见 OpenShell 的[指南](https://docs.nvidia.com/openshell/latest/how-it-works/policies/advisor)。

OpenWorker 自带的 `--allow-site` 在 OpenShell 内无效：沙箱策略由 OpenShell 更改，而非 OpenWorker。

## GitHub

附加 OpenShell 的 GitHub 提供方后，coworker 就能使用 `gh` 和 `git`。OpenShell 仅在这两个程序的请求中放入你的令牌。参见 OpenShell 的 [GitHub 推送访问](https://docs.nvidia.com/openshell/latest/tutorials/github-push-access)指南。

## 沙箱内的差异

- 桌面应用中的连接器不存在。沙箱启动时没有任何设置。
- 每次运行都保存在沙箱的 `/sandbox/.config/coworker/sessions/` 下。沙箱删除后即消失，请下载需要保留的内容。
- coworker 启动的程序可以像 OpenWorker 一样使用模型密钥，但无法读取密钥。