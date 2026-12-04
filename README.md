> **[中文化] openworker**
>
> 此项目是 [andrewyng/openworker](https://github.com/andrewyng/openworker) 的中文翻译版本。
> - 原项目 Stars: 20208
> - 主语言: Python
> - 许可证: MIT
> - 翻译日期: 2026-12-04
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

OpenWorker 是一个开源 AI 协作工具，包含两部分：**OpenWorker Desktop App**（桌面应用，用于研究、写作、代码审查、跨工具执行任务）和 **OpenWorker Harness SDK**（供开发者构建自己的 agentic 桌面/Web 应用）。它运行在用户本机，支持接入云端模型或本地 Ollama 模型，并通过审批机制、审计记录和可选沙箱来控制 AI 代理的行为。主要解决的是「让 AI 代理在真实工作流中执行操作，同时保持权限可控、行为可追溯」的问题。

### 快速上手（最短路径）

1. **下载桌面应用**（二选一）：
   - macOS (Apple Silicon)：访问 `https://download.openworker.com/mac`
   - Windows 10/11 (x64)：访问 `https://download.openworker.com/windows`
2. **打开应用，配置模型**：进入 **Settings → Models & Keys**，连接一个云端模型提供商，或指向本地 Ollama。
3. **选择工作文件夹**：给会话授权一个包含若干文本或 Markdown 笔记的文件夹。
4. **发起第一个任务**：粘贴以下请求（原文示例）：
   > Read the meeting notes in this folder. Create a one-page brief with the key decisions, open questions and next steps. Save it as `brief.md`. Leave the original notes unchanged and ask before writing the brief.
5. **审查审批请求**：跟随工具活动，在继续前审查任何审批请求，然后打开工作文件夹中的 `brief.md` 查看结果。

> 若想使用 SDK 而非桌面应用：原文提供 `npm install @openworkerai/harness-sdk`，但 SDK 的完整安装/启动步骤原文未在本文档中展开，请参考 `harness/README.md`。

### 环境要求

- **操作系统**：macOS 12+（Apple Silicon）；Windows 10/11 (x64)。原文未说明 Linux 桌面版支持情况。
- **硬件**：原文未说明具体硬件要求。
- **Python 版本**（针对 Python 包 `openworker`）：`requires-python = ">=3.10"`。
- **依赖**：Python 包依赖包括 `openai>=1.0`、`anthropic>=0.40`、`google-genai>=1.0`、`textual>=1.0`、`fastapi>=0.110`、`mcp>=1.28.1,<2` 等（详见 `pyproject.toml`）。
- **模型**：需自备云端模型 API Key，或本地运行 Ollama。
- **网络提示**：原文未提及国内镜像源；如需加速 npm/PyPI 下载，可自行更换镜像源。

### 常见坑与注意事项

- **Windows 构建未签名**：原文明确说明 Windows 版本尚未代码签名，SmartScreen 会发出警告，签名工作仍在进行中。
- **需要模型 Key 或本地模型**：桌面应用必须配置云端模型 Key 或指向 Ollama 才能使用，原文未提供免 Key 的运行方式。
- **审批机制是硬性设计**：危险/不可逆操作始终需要人工审批，即使开启全自动批准模式也不会降低这些底线，首次使用需预期会有审批打断。
- **桌面应用处于 open beta**：原文说明应用处于公开测试阶段，支持自动更新，可能存在粗糙之处。

---



---

<h1 align="center">OpenWorker</h1>

<p align="center"><strong>面向日常工作的桌面应用。<br>驱动你的 AI 创意的 Harness SDK。</strong></p>

<p align="center"><strong><a href="https://openworker.com">openworker.com</a></strong> · <a href="#use-the-openworker-desktop-app">桌面应用</a> · <a href="#build-agentic-apps-using-openworker-harness-sdk">Harness SDK</a> · <a href="https://github.com/andrewyng/openworker/issues">Issues</a></p>

<p align="center"><a href="https://trendshift.io/repositories/91434?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-91434" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/91434/daily" alt="andrewyng%2Fopenworker | Trendshift" width="250" height="55"/></a></p>

使用 **OpenWorker 桌面应用**，在你已有的工具中完成调研、写作、代码审查和任务执行。或者用 **OpenWorker Harness SDK** 构建你自己的智能体桌面应用和 Web 应用。

可自由选择云端或本地模型。为智能体设置权限，并决定哪些操作需要你的批准。

> 本 README 主要介绍 **OpenWorker 桌面应用**。SDK 的安装、示例和架构请参阅 [**OpenWorker Harness SDK README**](harness/README.md)。

## 使用 OpenWorker 桌面应用

你的日常工作 AI 同事。从一个请求出发，得到一份准备好的简报、一个整理好的文件夹，或一个已审查的 Pull Request。

它运行在你的机器上。自带模型密钥，或通过 Ollama 本地运行，并选择它可以访问哪些集成。命令可在 [NVIDIA OpenShell](docs/openshell.md) 沙箱中运行。审批和安全控制详见[设计即治理](#governed-by-design)。

[![OpenWorker 桌面应用的工作原理](docs/assets/how-it-works.png)](https://openworker.com)

<a id="download"></a>

[⬇ macOS (Apple Silicon)](https://download.openworker.com/mac)
<sub>macOS 12+ · 已签名并公证 · 自动更新</sub>

[⬇ Windows 10/11 (x64)](https://download.openworker.com/windows)
<sub>构建尚未代码签名，SmartScreen 会发出警告；签名正在进行中</sub>

打开应用，添加模型密钥（或指向 Ollama），然后让它做点真实的事。

OpenWorker 桌面应用处于公开测试阶段，支持自动更新。欢迎提交 [Issue](https://github.com/andrewyng/openworker/issues)，帮助我们打磨细节。

<a id="build-with-the-openworker-harness-sdk"></a>

## 使用 OpenWorker Harness SDK 构建智能体应用

为你的桌面应用、Web 应用或本地工具赋予智能体能力。你专注构建产品体验，OpenWorker 负责智能体循环、工具调用、审批、流式传输和持久会话。

使用 npm 上的 TypeScript SDK，或将 Rust 引擎嵌入你的应用。从一个智能体开始，随应用成长再添加子智能体、团队、OpenShell 沙箱和可观测性。

```sh
npm install @openworkerai/harness-sdk
```

[**探索 Harness SDK →**](harness/README.md) ·
[桌面指南](docs/harness/guides/desktop.md) ·
[Web 指南](docs/harness/guides/server.md) ·
[用你的编码智能体构建](skills/README.md)

本 README 其余部分聚焦 OpenWorker 桌面应用。SDK 文档请继续阅读 [Harness SDK README](harness/README.md)。

<a id="use-cases"></a>
<a id="desktop-app-use-cases"></a>
<a id="what-it-can-do"></a>

## 桌面应用能做什么

| 你的工作 | OpenWorker 如何帮忙 |
|---|---|
| **调研与创作** | 将笔记、文件和研究转化为简报、文档、电子表格和报告。 |
| **审查安全风险** | 扫描代码和依赖，审查云配置，调查安全事件。提议的代码修复在批准前会重新扫描和审查。 |
| **跨工具协作** | 汇集 GitHub、Slack、邮件、日历等已连接的应用。通过 MCP 添加工具。 |
| **从 Slack 委派任务** | 提及 `@OpenWorker`；任务在你的桌面运行，回复返回该话题。 |
| **自动化重复工作** | 安排晨间简报、周报等可重复任务，并提供记录供审查。 |
| **选择你的模型** | 连接云服务商，或通过 Ollama 及其他兼容服务器使用本地模型。 |
| **控制智能体操作** | 审查审批、检查已记录的操作，并用 OpenShell 或平台沙箱隔离受支持的命令。 |

专业同事自带特定工作的工具和指令。安全同事率先推出。

<a id="how-it-works"></a>
<a id="how-the-desktop-app-works"></a>

## 试试你的第一个任务

从一个会议记录文件夹开始。本示例无需连接任何应用。

1. **选择模型。** 打开 **设置 → 模型与密钥**，连接服务商或本地模型。
2. **选择工作文件夹。** 授予会话访问一个包含若干文本或 Markdown 笔记的文件夹。
3. **请求一份简报。** 粘贴下面的请求，跟踪工具活动，并在继续前审查所有审批请求。

> 阅读本文件夹中的会议记录。创建一页简报，包含关键决策、待解决问题和后续步骤。保存为 `brief.md`。保持原始笔记不变，写简报前先询问。

![示例工作流：审查提议的写入后，会议记录变成简报](docs/assets/first-task.svg)

在工作文件夹中打开 `brief.md` 并审查。在同一会话中继续：“让后续步骤更具体，并标出任何没有负责人的事项。”

## 设计即治理

桌面应用结合了审批、记录的工具活动和可选沙箱。你可以审查提议的操作，并决定授予多少自主权。

<details>
<summary>审批、审计追踪和沙箱如何工作</summary>

治理是架构本身，不是插件——智能体无法给自己授予新权限，任何提示词也无法让它绕过关卡。四个层级，全部在本仓库中：

1. **硬性底线。** 一组危险且不可逆的操作始终只能由人执行。任何模式——包括全自动批准——都无法降低这些底线；它们始终升级给你。
2. **逐级获得的自主权。** 操作默认需审批。一次性批准可升级为常设规则，再升级为配置允许列表——每一步都明确、可见、可撤销。在自动批准模式下，审查模型放行常规操作，将不确定的操作升级给你；反复拒绝会触发断路器，暂停审查模型并交还控制权。审查结论是判断而非保证——底线和审计追踪才是它们的后盾。
3. **能回答“谁做的，为什么？”的审计追踪。** 每次工具调用都记录其审批来源——自动批准、用户批准或拒绝，并附审查模型的理由——随对话持久保存。

4. **为智能体运行内容提供沙箱。** 会话的命令和文件工具可在 [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) 沙箱中运行——每个智能体一个 Linux 容器，只持有会话的文件夹，别无其他：没有密钥，没有其他文件，只有网络主机允许列表。智能体循环、模型密钥和连接器留在墙外，因此到达命令的提示注入会落在一个空盒子里。在 Mac 上，通过 macOS 内置沙箱即可获得同等保护，无需安装任何东西；在 Windows 上，通过一个无法看到你配置文件的隐藏本地账户实现。参见 [docs/openshell.md](docs/openshell.md)、[docs/macos-sandbox.md](docs/macos-sandbox.md) 和 [docs/windows-sandbox.md](docs/windows-sandbox.md)。

无人值守运行绝不自我批准：其请求停留在收件箱中，直到有人回答。发现漏洞？参见 [SECURITY.md](SECURITY.md)。

</details>

## 自带模型

连接 OpenAI、Anthropic、Google Gemini、OpenRouter 等服务商，或通过 Ollama、LM Studio、llama.cpp 或 vLLM 使用本地模型。在 **设置 → 模型与密钥** 中选择和切换模型。

服务商选项、账户连接和自定义端点参见[桌面应用模型设置](docs/desktop-models.md)。SDK 开发者可使用单独的[模型与凭据指南](docs/harness/guides/providers.md)。

<a id="privacy"></a>

## 桌面应用隐私

OpenWorker 桌面应用本地优先。一切都在你的机器上：智能体循环、对话、连接器令牌和模型密钥——全部存放在应用的本地密钥存储中。唯一的云端组件是一个为连接器代理 OAuth 握手的小型服务。你始终可以在不登录的情况下使用应用——通过手动创建的凭据/API 密钥使用连接器。

## 文档

| 从这里开始 | 你会找到 |
|---|---|
| [桌面应用模型设置](docs/desktop-models.md) | 云服务商、OpenRouter 账户和自定义端点。 |
| [本地模型](docs/local-servers.md) | 连接在你自己的硬件上运行的模型。 |
| [审批与安全](#governed-by-design) | 桌面应用如何处理权限和记录操作。 |
| [NVIDIA OpenShell](docs/openshell.md) | 为桌面应用设置沙箱化的命令和文件执行。 |
| [Harness SDK](harness/README.md) | SDK 安装、架构和示例。 |
| [构建桌面应用](docs/harness/guides/desktop.md) · [构建 Web 应用](docs/harness/guides/server.md) | 通过可运行的应用学习 SDK。 |
| [应用构建技能](skills/README.md) | 使用 OpenWorker、Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI、OpenCode 或 Windsurf 构建。 |
| [SDK 故障排查](docs/harness/guides/troubleshooting.md) | 诊断 SDK 设置和运行时问题。 |

<a id="run-from-source"></a>

## 从源码运行桌面应用

<details>
<summary>开发环境设置和架构</summary>

桌面应用使用 Python 智能体引擎。Harness SDK 为你构建的应用提供单独的 Rust 引擎。

底层结构：

```text
┌────────────────────────────────────────────────┐
│              OpenWorker Desktop App            │  native shell + GUI
├────────────────────────────────────────────────┤
│           local agent server (Python)          │  engine · tools · connectors - built on aisuite
├───────────────┬────────────────┬───────────────┤
│  your files   │   your tools   │  your model   │  everything runs with your keys,
│  & terminal   │ 25+ connectors │  any provider │  on your machine
└───────────────┴────────────────┴───────────────┘
```


前置条件：Python 3.10+、Node 20+，以及（桌面外壳所需的）通过 [rustup](https://rustup.rs/) 安装的 Rust 工具链。

```shell
git clone https://github.com/andrewyng/openworker
cd openworker

# 1. One-time bootstrap - creates the Python venv at .venv
#    (on Windows, run from Git Bash or WSL)
bash packaging/setup_dev_env.sh

# 2. Start the local agent server
.venv/bin/python -m coworker.server.run --cwd ~/some/project --port 8765
#    (Windows: .venv\Scripts\python -m coworker.server.run ...)

# 3. In a second terminal, start the UI
cd surfaces/gui
npm install
npm run dev        # browser UI on the Vite dev port
```

独立服务器在每次启动时创建令牌，位于
`<state-dir>/sidecar-8765.token`；Vite 启动时读取该仅限用户的文件。
直接调用 API 时，在 `X-OpenWorker-Token` 请求头中发送其值。
桌面应用改用内存中的启动令牌，从不写入磁盘。

要运行完整桌面应用而非浏览器 UI，将第 3 步替换为 `npm run tauri dev`（在 `surfaces/gui/` 下）——Tauri 外壳会启动窗口并自行监管服务器。

测试：`.venv/bin/pytest`（服务器），`surfaces/gui` 中的 `npm test` 和 `npm run e2e`（GUI 单元测试 + 封闭式端到端测试）。桌面安装包用 `packaging/build_dmg.sh` / `packaging/build_windows.ps1` 构建。

</details>

## 仓库结构

| 目录 | 内容 |
|---|---|
| `coworker/` | Python 后端——智能体引擎、模型服务商、连接器、MCP 客户端、记忆、自动化 |
| `harness/` | Rust 智能体运行时、Rust/TypeScript SDK、服务和 SDK 示例 |
| `surfaces/gui/` | 桌面应用——React UI + 监管服务器的 Tauri 外壳 |
| `stt/` | 语音输入的语音转文本边车（Rust） |
| `packaging/` | 安装包构建（macOS DMG、Windows）、自动更新清单、开发引导 |
| `docs/` | 设计规范和决策日志 |
| `tests/` | 后端测试套件 |

## 基于 aisuite 构建

OpenWorker 桌面应用的引擎基于 [**aisuite**](https://github.com/andrewyng/aisuite) 构建，这是一个轻量级 Python 库，提供跨 LLM 服务商的统一聊天补全 API，以及带工具、工具包和 MCP 支持的智能体层。如果你想构建自己的智能体 harness 而非使用我们的，从那里开始；本仓库是 aisuite 能力的实用参考。

OpenWorker 最初在 aisuite 仓库内开发，后迁至此处独立发展；感谢 aisuite 贡献者，本项目建立在其工作之上。

## 贡献

欢迎贡献和 Bug 报告——提交 [Issue](https://github.com/andrewyng/openworker/issues) 或 Pull Request。应用