# 黄金测试，第 1 阶段

*2026-10-31 随 [recording-format.md](../../recording-format.md) 1.0 版冻结。由 `phase-1/lab/make_golden.py` 生成，由 `phase-1/lab/check_golden.py` 校验。*

## 黄金测试是什么

**背景。** OpenWorker 的可观测性实现了两遍：现在在桌面应用的 Python 引擎中，之后在 Rust 测试框架 SDK 中。两个引擎都把相同的五个记录事件（`turn_started`、`turn_ended`、`step_started`、`step_updated`、`step_ended`）发给记录器，由记录器把它们折叠成轮次和步骤。如果两个记录器把相同的事件折叠成相同的记录，那么无论哪个引擎执行工作，应用的界面、token 数字和导出都一致。黄金测试检查的正是这一点：**事件进，记录出**（技术设计 §3.2 和 §14，"共享测试"）。

本文件夹中的每个场景都是第 1 阶段实验室对真实引擎的一次脚本化运行（[phase-1/scenarios.md](../../phase-1/scenarios.md)），捕获为：

| 文件 | 内容 |
|---|---|
| `<id>/events.jsonl` | 该次运行发出的每个记录事件，每行一个 JSON 对象，按记录器折叠它们的顺序排列 |
| `<id>/expected-recording.json` | 实验室记录器从中折叠出的记录：`{"turns": [...], "steps": [...]}`，由实验室的 `canonical_json` 写出，采用记录格式 1.0 |
| `<id>/expected-numbers.json` | 第 1 阶段界面显示的每个数字，由实验室的 `calculator.py` 从该记录计算得出 |
| `index.json` | 场景列表：标题、计数、已知缺口、模拟的部分、第二次运行是否以相同顺序发出事件 |
| `vectors/` | recording-format.md 的测试向量，机器可读形式：`usage.json`、`raw-exchange-<wire>.json`、`piece-store.json` |

共有 **30 个场景**：S1-01 到 S1-13、S1-16，以及 M-01a、M-01b、M-02 到 M-05、M-06a、M-06c、M-07 到 M-10、M-12 到 M-14 和 M-17。

**不在此处。** 只有让一轮经过记录器的场景才产生事件。独立场景 S1-14（机器与提供方标记）、S1-15（协作者指纹）和 M-11（token 映射）测试的是小函数，不是记录器；S1-14 和 S1-15 由标记规则覆盖，M-11 由 recording-format.md 第 5 节的用量测试向量（以及 `vectors/usage.json`）覆盖。S1-17 是实机运行检查清单，不是脚本化场景。

## 格式 1.0（在 1.1 下有效）

格式 1.1（2026-11-03）只新增两个决策值：`readonly_tier` 和 `gate_tier`。此处没有场景使用它们，因此本文件夹中每个文件都未变，且在 1.1 下有效。


**背景。** 这里的文件是记录格式 1.0。实验室记录器于 2026-10-31 升级到该格式，本文件夹据此重新生成，因此：
- 每个 `events.jsonl` 中的事件都是格式 1.0 事件（recording-format.md 第 2 节）：每个事件都有 `v`、`at_ms` 和 `mono_ms`；内容放在各自的 `content` 部分；每个 `step_ended` 都携带该步骤标识的副本；`turn_started` 携带 `first_message_id`；
- 每个 `expected-recording.json` 都存储 `duration_ms`（从不存 `ended_at`）、`call_index`、自动批准器的 `result`、每轮的 `schema_version`，以及按第 4 节规范顺序排列的步骤，`seq` 按轮计数；
- 每个预期记录和每个事件都通过 [recording-format.schema.json](../../recording-format.schema.json) 校验：**30 个记录全部通过，466 个事件全部通过**（`check_golden.py --schema`，任何无效文件都会失败）；
- `check_golden.py --design-order` 按 recording-format.md 所写的规范顺序重新排序每个记录：全部 30 个都符合该顺序。S1-11 有一处并列直到 `name`，由规则 6（父级的 `call_index`）打破。

**重新生成文件夹时变动了什么。** 数字（`expected-numbers.json`）在任何场景中都未变。步骤顺序只在设计顺序规则要求的地方改变：
- S1-05 和 S1-07：与下一次模型调用同一毫秒的被拒绝工具调用（零长度）现在排在该调用之前（零长度优先，M-R3）；
- S1-10 和 M-06a：同时开始的摘要及其自身的模型调用，现在摘要在前（类型顺序 `context, summary, model, …`）；
- M-09 和 M-10：轮内顺序未变，但步骤现在按轮列出（M-10 第一轮的标题调用与该轮一起列出）。

事件比以前少（466，原为 559）：步骤的 `message_id` 现在随其 `step_ended` 到达，因此携带它的单独 `step_updated` 事件已消失。

## 第二个引擎如何使用

1. 对每个场景文件夹，逐行读取 `events.jsonl`。每行是一个事件。
2. 按文件顺序把事件传给全新的记录器：不携带其他场景的状态。
3. 把折叠出的记录写成 JSON：`{"turns": [...], "steps": [...]}`，轮按 `started_at` 再按 `turn_id` 排序，步骤按 `seq` 排序。
4. 按下面的规则与 `expected-recording.json` 比较。
5. 从记录计算界面数字，与 `expected-numbers.json` 比较。

Python 参考实现就在 `check_golden.py` 中这样做，只用到 `recorder.py` 和 `calculator.py`：不需要 OpenWorker 引擎。

## 比较规则

- **比较 JSON 值，不比较文本。** 键顺序和空白无关紧要；`1` 和 `1.0` 是不同的值（计数和时间是整数）。
- **ID 按原样比较**，只有一处重命名。记录中的每个 ID 都来自事件（轮 ID、步骤 ID、调用 ID、消息 ID），因此相同事件在任何引擎中给出相同 ID。但实验室的步骤 ID 来自一个计数器，其顺序取决于线程时序，因此实验室的 `canonical_json` 按步骤在文件中的位置（轮按顺序，每轮的步骤按 `seq`，然后是无轮步骤）把每个步骤 ID 重命名为 `s1`、`s2`、……，并以同样方式重命名 `parent_step_id` 和摘要的 `attrs.model_step_id`。第二个引擎与这些文件比较时应用相同的重命名。
- **时间精确比较。** 场景是脚本化的，因此每个时间都精确（从 0 起的毫秒）。设计中的"忽略 ID 和精确时间"适用于第二类测试，即运行真实引擎并检查其发出的事件；该集合尚不在此文件夹中。
- **比较 `seq`**，因此规范顺序也受到测试。
- **`cache_share`** 是四舍五入到 3 位小数的分数；没有步骤报告缓存读取时为 `null`。
- **其他一概不忽略。**

**`expected-numbers.json`。** `usage` 保存会话数字（设计 §6.3）：`pill`（token 药丸）、`at_least`（"≥"标记）、`unreported_calls`、`failed_calls`、`overflow_calls`（超过上下文限制的调用）、`by_purpose`、`by_model`（非主用途会加到键中，例如 `anthropic:claude-sonnet-5 (title)`）、`cache_share`，以及 `auto_approver_checks_not_reported`（Draft 4 计数，自 TD-16 起处处为 0）。场景有多个会话时（M-09），`usage_by_session` 按会话重复这些数字。`buckets_by_turn` 保存每轮的时间桶（设计 §7.1）：`waiting`、`tools`、`model`、`auto_approver`、`summary`、`other`、`other_shown` 和 `total`，单位为毫秒。

## 事件如何捕获

事件正是实验室引擎钩子发出的内容，按记录器折叠它们的顺序排列；事后不做任何修正。实验室在轮的第一条消息追加后发出 `turn_started`，以便携带 `first_message_id`；该轮的其他事件等待它，并保留它们发生的时间。

少数在多线程上有工作的场景（S1-07、S1-11、M-17）每次运行发出事件的顺序略有不同，但每种顺序都折叠成相同的记录；文件保存的是一次运行的顺序，因此重新生成它们可能重排其 `events.jsonl` 的行，而不改变预期记录。`index.json` 按场景说明最后一次 `make_golden.py` 的两次运行是否以相同顺序发出事件（`events_identical_on_second_run`）；对这三个场景，这取决于线程时序。

## 已知缺口

**背景。** 已知缺口是当今引擎发送的内容少于设计要求的地方，由列出的引擎变更修复。本测试中事件来自当今引擎，因此预期记录显示该缺口；折叠本身正确并通过。引擎变更落地后，事件改变，本文件夹重新生成。

| 位置 | 缺口 | 文件目前显示 | 修复于 |
|---|---|---|---|
| S1-13 | V-04：沙箱的 `network_note()` 只返回主机，不返回计数、首次时间或 `late` | `content.blocked` 条目的 `count`、`first_at` 和 `late` 为 `null`（格式的"未报告"），且 `attrs.sandbox.blocked_count: null` | E13 |
| M-07 | C-5：坏参数的 `TOOL_FINISHED` 事件没有工具调用 ID；实验室从转录中找到它 | 记录中无内容，记录有效；实验室在旁边注明回退，脚本化检查报告该缺口 | E1 |
| `vectors/usage.json`，来自 M-11 | V-20：应用忽略 Ollama 的 `prompt_eval_cached_count` | 三个 Ollama 向量在 `check_golden.py --vectors` 中失败 | E3 |
| `vectors/usage.json`，来自 M-11 和探测 | V-21：应用不读取 `cache_write_tokens` 并减去它 | `openai-chat-probe-call-1` 失败 | E3 |
| `vectors/usage.json` | V-13（缓存写入为 0 被记录为未报告）、V-15（未读取 Anthropic 思考 token） | 另有四个向量失败 | E3 |

实验室的 `provider_facts` 现在与设计的名称完全一致，因此原始交换向量对 `provider_meta` 和 `provider_facts` 都通过（它们的 `lab_provider_facts_differs` 列表为空）。

模拟的部分（决策模型审查者、沙箱、标题调用、`resolved_by`、触发器）在 `index.json` 中按场景列出。

## 如何重新生成和检查

在 `phase-1/lab/` 下，已安装 openworker（`pip install -e <openworker checkout>[dev]`）；Windows 上设置 `PYTHONIOENCODING=utf-8`：

```bash
python make_golden.py               # rewrite every scenario folder and index.json
python make_golden.py S1-03         # rewrite one scenario
python make_golden.py --vectors     # rewrite vectors/ from the scripted values and the captured live runs
python check_golden.py              # replay every scenario and compare; exit code 1 on any difference
python check_golden.py --schema     # also validate every file against recording-format.schema.json (pip install jsonschema)
python check_golden.py --design-order  # also re-sort by recording-format.md section 4 and report any difference
python check_shared_files.py        # check attributes.yaml, the schema and recording-format.md agree (pip install pyyaml)
python check_golden.py --vectors    # also run the test vectors through the app's code; known gaps reported
```

`make_golden.py` 拒绝写入场景，除非重放其捕获的事件得到该次运行自己的记录和数字、第二次运行得到相同记录，且事件和记录通过 Schema 校验。它从不更改实验室的文件或 `phase-1/runs/` 中的运行。

对黄金文件的任何更改都遵循 recording-format.md 第 7 节的变更规则：新格式版本、变更日志条目、重新生成的文件，以及两个引擎都更新。