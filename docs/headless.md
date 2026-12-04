# 无人值守运行 OpenWorker

OpenWorker 有两种无头模式，回答的是不同的问题。

| 命令 | 作用 | 由谁驱动 |
|---|---|---|
| `openworker up`（在 `openworker join` 之后） | 让这台电脑持续作为桌面应用控制的机器运行 | 桌面应用：任务和聊天通过其通道到达 |
| `openworker run` | 运行一个任务直到结束然后退出，留下记录 | 你在终端、脚本、CI 任务或评估框架中 |

本页讲的是 `openworker run`，以及决定"智能体本该停下来询问时会发生什么"的两个开关。

## 两个开关：批准与回答

**批准（Approving）** 是对智能体已决定发起的工具调用做是/否判断。由人、审查模型或权限*模式*来回答。

**回答（Answering）** 是智能体索要它没有的东西：一个问题、一个文件夹、一次工具安装。答案是内容，不是权限。由人回答、搁置到收件箱，或由引擎提供。这就是*值守（attendance）*设置。

### 模式（批准）

| 模式 | 常规工具调用 | 安全检查（运行下载的文件、在工作区外写入、编辑 git hooks / CI / 设置文件、授予超出会话的权限、把疑似机密的文件或值发送到本机之外） |
|---|---|---|
| `ask` | 询问 | 询问 |
| `auto-approve` | 由审查者决定；不确定的一律询问 | 询问 |
| `bypass-approvals` | 运行 | 询问 |
| `dangerously-bypass-approvals` | 运行 | 运行，每次记录为"由模式放行" |

`bypass-approvals` 适合不要审查者、少弹提示但保留基本检查的人。`dangerously-bypass-approvals` 批准一切并关闭检查。只在一台一次性机器或容器上使用。桌面应用从不提供它；服务器仅在以 `--allow-dangerous-mode` 启动时接受它，开启时 `openworker run` 会打印一行警告。

### 值守（回答）

| 值守 | 问题、文件夹请求、固定工具安装 | 只有人能清除的批准卡 |
|---|---|---|
| `attended` | 显示在屏幕上 | 显示在屏幕上 |
| `inbox` | 搁置到收件箱直到有人回来 | 搁置到收件箱 |
| `auto` | 由引擎按固定规则回答并记录 | 拒绝，除非模式将其放行 |

在 `auto` 下：

- 问题得到：*"无人可用。选择仍能满足任务原文要求且破坏性最小的选项。"*
- 文件夹请求被拒绝并给出指引：在工作区内工作（或在危险模式下，用 shell 处理工作区外的路径），若任务离开用户就无法继续，则停下并说明缺少什么；
- 固定目录工具（`coworker/toolchain.py` 目录中的任何工具）由经过验证的安装器安装，版本和校验和与桌面卡片所用一致；
- 本需要人处理的批准卡被拒绝，绝不搁置。不会挂起。

桌面应用把 `auto` 作为无人值守开关的第三档（"我不在时替我回答"）；在那里它只能与保留检查的模式组合，所以最坏情况是一张被拒绝的卡。

## `openworker run`

```
cd ~/src/project
openworker run --prompt "Fix the failing test in tests/test_parser.py"
```

任务来自 `--prompt`、`--prompt-file`，或通过管道传入时的标准输入。协作者的答案打印到标准输出；进度、提示和结尾摘要行输出到标准错误。

### 一次运行会从本机读取什么

一次运行使用本机的 OpenWorker 设置：默认模型、已存储的提供商密钥、你已连接的连接器、沙箱及其允许的站点。它只读取，不修改任何一项。它唯一可能写入的是续期的登录，与应用在登录过期时的行为相同。

连接器的操作和其他工具调用一样经过批准模式。

每次运行是独立进程。从两个终端启动的两次运行除这些设置外不共享任何东西，各自保存为独立会话。

应用和任意数量的运行可以同时工作。当登录需要续期时，其中一个续期，其余使用结果。

### 批准与问题

两者相互独立，各有自己的开关。

**批准**遵循 `--approval-mode`（见上表）。默认为 `ask`。

| | 批准卡 |
|---|---|
| 在终端 | 在终端询问：本次允许、本会话允许，或拒绝 |
| 无终端（管道、CI 任务） | 拒绝并记录；不会挂起 |

无终端时，模式 `ask` 拒绝所有批准，运行启动时会说明这一点。无人值守的运行请使用 `--approval-mode auto-approve`（由审查者决定）或 `--approval-mode bypass-approvals`。

**问题**遵循 `--auto-answer`。

| | 协作者提出的问题 |
|---|---|
| 在终端 | 在终端询问 |
| 在终端且带 `--auto-answer` | 按上述固定规则回答并记录 |
| 无终端 | 按固定规则回答并记录 |

`--auto-answer` 不影响批准：在终端仍会询问。

另外两种请求与问题归为一类。请求另一个文件夹（读或写）在终端询问：允许、只读允许、拒绝，或换一个文件夹；带 `--auto-answer` 或无终端时按规则拒绝。固定工具安装在终端询问，否则按规则安装。

### 选项

| 标志 | 含义 |
|---|---|
| `--prompt TEXT` / `--prompt-file PATH` | 任务。两个标志都不给时，通过管道传入则从标准输入读取任务（`cat task.md \| openworker run`）；`--prompt-file -` 效果相同 |
| `--workspace DIR` | 智能体工作的文件夹；省略时为当前文件夹 |
| `--add-dir DIR` | 工作区之外智能体可读写的额外文件夹（可重复），用于输出契约位于工作区之外的框架——例如 `--add-dir /output`。文件工具在所有模式下都只写入会话的文件夹内；shell 不受此限制，因此没有此项时交付会取决于模型恰好选了哪个工具。记录在 `summary.json` 的 `args.extra_dirs` 下。 |
| `--coworker ID` | 执行任务的协作者，按 id：`cowork`（默认）或 `code`。未知 id 以退出码 2 停止运行 |
| `--model ID` | `provider:model` 或 `provider/model`（第一个斜杠分割）。默认：本机设置 |
| `--approval-mode` | `ask`（默认）、`auto-approve`、`bypass-approvals`、`dangerously-bypass-approvals` |
| `--auto-answer` | 无人回答问题；见上文 |
| `--allow-site HOST[:PORT]` | 本次运行的命令和网络工具可访问的站点，附加于本机允许的站点（可重复）。仅对本次运行有效；本机列表不变。精确主机名，不支持通配符 |
| `--allow-sites-file FILE` | 同上，从文件读取：每行一个 `HOST[:PORT]`，`#` 开始注释 |
| `--out DIR` | 记录存放位置。默认：OpenWorker 状态文件夹中的 `sessions/<workspace path>/<session id>/`，工作区路径中的斜杠写成短横线 |
| `--isolated` | 不从本机读取任何东西；见下文 |
| `--reasoning-effort` | `low` … `max`，发送给提供商；未设置 = 提供商默认值，会被记录 |
| `--max-output-tokens`、`--max-iterations`、`--timeout-seconds` | 上限；当外层运行器自行强制超时时用 `--timeout-seconds 0` |
| `--no-web-tools` | 从不提供 `web_search` / `web_fetch`；用于封闭评估运行和隔离网络的工作（防火墙只是拒绝调用，此项移除工具，`summary.json` 记录 `web_tools: false`） |
| `--tool-result-max-bytes` | 限制每个工具结果的大小（默认 10,000；0 = 关闭）；完整文本溢出到 `out/tool-output/` 下 |
| `--provider-order` | 仅 OpenRouter：固定上游主机，不回退 |
| `--trajectory-atif PATH` | 同时把轨迹写到这里 |

### 隔离运行，用于基准测试

```
openworker run --isolated --prompt-file task.md --workspace /work \
    --model anthropic/claude-sonnet-5 --approval-mode bypass-approvals --out ./run-record
```

`--isolated` 不从本机读取任何东西：无设置、无存储的密钥、无沙箱。模型密钥来自环境变量（`ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`TOGETHER_API_KEY`、`OPENROUTER_API_KEY` 等），OpenWorker 的状态和临时文件夹放在 `--out` 下。这样两台电脑上同一任务的两次运行从同一起点开始。它需要 `--out` 和 `--model`，框架还应传入 `--approval-mode`，以便记录中写明。

### 退出码

| 码 | 含义 |
|---|---|
| 0 | 任务完成 |
| 1 | 运行在写出记录前崩溃 |
| 2 | 命令行无法按给定方式运行 |
| 3 | 运行提前停止（时间限制、模型错误、迭代限制、回复被截断）；记录已写出 |
| 130 | 被 Ctrl-C 或停止信号（`timeout`、CI 任务或 `docker stop` 发送的信号）停止；记录已写出 |

### 记录

| 文件 | 内容 |
|---|---|
| `trajectory.json` | 以 ATIF-v1.7 格式记录运行，含每次调用的 token 数、服务主机，以及根据 `coworker/headless/prices.yaml` 估算的成本（仅作交叉核对；消费方应自行对计数计价） |
| `summary.json` | 结果、迭代次数、工具调用、token、成本、参数、所用上下文窗口和压缩触发条件、服务过本次运行的主机 |
| `answers.json` | 引擎代缺席用户给出的每个回答：被拒绝的卡、被放行的检查、已回答的问题、被拒绝的文件夹请求、安装 |
| `events.jsonl` | 每个引擎事件，按顺序，发生时即写入 |
| `messages.json` | 最终对话，以 OpenWorker 自身的格式 |
| `model_calls.jsonl` | 每次模型调用一行：停止原因、用量、上限、effort、主机 |
| `provider_errors.log` | 失败模型调用的完整因果链，凭据已脱敏 |
| `audit.db` | 该会话的 OpenWorker 审计日志 |

若某一轮中 auto-approve 让操作在没有批准卡的情况下运行（安全变更层级或审查者"允许"），该轮以 `events.jsonl` 中的 `turn_summary` 事件结束，紧接在结束该轮的事件之前。其 `count` 是运行并生效的变更数；`failed` 统计出错、非零退出或超时的尝试，`reads` 统计只读操作（只读命令层级、网络读取）。`actions` 列出每一项，含其工具调用 id、工具、来源、效果（`change` 或 `read`）、状态、放行它的层级（若有），以及 shell 命令的 `exit_code`、`timed_out` 或 `background` 标志。审计日志可用同一调用 id 过滤（`/v1/audit?call_id=…`）。`tool_proposed` 和 `tool_finished` 事件携带相同的 `tool_call_id`。

轨迹和退出码是稳定的契约。

提供商的瞬时故障或空回复不会结束运行：运行器等待后用提示重新进入对话。等待时间递增：2 秒、5 秒、10 秒、30 秒、60 秒、120 秒、240 秒、300 秒、300 秒。前几次较短，因为常见故障是单次连接中断，下一次请求即可通过。永久性错误（密钥错误、未知模型、上下文溢出）不重试。

每次重试打印一行，含错误及其原因，例如
`provider error (APIConnectionError: Connection error. Cause: the proxy answered 403
Forbidden); retry 1/9 in 2s`。停止信号或 Ctrl-C 会立即结束运行，重试等待期间亦然，记录仍会写出。