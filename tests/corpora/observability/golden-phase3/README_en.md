# 黄金测试，第 3 阶段

*编写于 2026-11-04，使用 [recording-format.md](../../recording-format.md) 1.3 和 [signals.yaml](../../signals.yaml) 0.6；同日为 0.7 重建，0.7 仅新增未安装向量。由 `phase-3/lab/make_golden3.py` 生成，由 `phase-3/lab/check_golden3.py` 校验。*

## 这是什么

**背景。** 第 3 阶段汇总大量录制：Usage 页面、coworker 页面、TeamView 和 Scheduled 视图。它还新增了跨多个轮次的检查。两个引擎对相同录制必须给出相同总计，对相同团队、安全任务或自动化给出相同问题。本文件夹固定这两者。

场景分两类。

**汇总场景（S3-01 至 S3-15）。** 将 `recording.json` 和 `issues.json` 输入引擎的汇总。输出必须恰好等于 `expected-rollup.json`。

| 文件 | 内容 |
|---|---|
| `recording.json` | 轮次和步骤，格式 1.3 录制，符合 [recording-format.schema.json](../../recording-format.schema.json)。S3-01 为 30 天（1.3 MB），每行一个轮次或步骤 |
| `issues.json` | 每个轮次的存储检查结果，`{turn_id: {warn, info}}`，未检查的轮次为 `null`。汇总读取存储结果，不运行检查 |
| `expected-rollup.json` | `turns`：每个轮次的总计、"至少"、未上报、失败和超限调用、等待和活跃时间、审批卡片、警告。`pills`：每个会话的总计。`rollups`：11 个分组的分组总计，键用 `\|` 连接，无值时为 `null`。`turn_counts`：轮次数、已检查数和有警告数。`no_turn`：代理调用。`approver`：自动批准条 |
| `scenario.json`（S3-11） | S3-01 删除一个会话：来自步骤的总计，以及来自用量账本的总计 |

每个汇总使用 [vectors/days-europe-london.json](vectors/days-europe-london.json) 中查看者的天数。规则见 [tracing-spec.md](../../tracing-spec.md) §6：
- 步骤属于其轮次；
- 轮次属于其开始的那一天；
- 一天是查看者的本地日。

**检查场景（S3-40 至 S3-62）。** 将 `input.json` 输入引擎的序列和任务检查。输出必须恰好等于 `expected.json`。

| 类型 | `input.json` 内容 | `expected.json` 内容 |
|---|---|---|
| `team`（S3-50） | 一个 lead 和三个 worker 的 1.3 录制，58 个轮次，含 `wake` 和 `stamp.team` | 95% 门槛下由 1.2 解释的轮次（33）和由 1.3 解释的轮次（57）；按唤醒原因拆分，合计等于团队总计；`lead_polling`；以及轮次检查 `wake_capped` 和 `watchdog_nudged` |
| `approvals`（S3-53） | 含审批卡片及其工具步骤（`args_hash`）的录制 | `same_approval_twice` |
| `board`（S3-54、S3-54c） | 按序列顺序的看板转换，以及 `blocks` 链接 | `reviewed_before_prereq` |
| `coverage`（S3-40 至 S3-44） | 声明 `persona_coverage` 的 coworker 单轮录制，含扫描步骤（`scanner`、`exit_code`），以及任务的报告、发现和修复 | 触发的覆盖率检查及其事实 |
| `automation`（S3-60 至 S3-62） | 自动化的运行（按顺序），S3-62 还包括运行轮次的录制（`automation`）和存储结果 | 每次运行的健康状态和 `failed_in_a_row` |

**向量。**

| 文件 | 内容 |
|---|---|
| `vectors/days-europe-london.json` | 从 2026 年 10 月 6 日起的 30 个本地日，格式为 `[label, start, end)` epoch 毫秒。10 月 25 日为 25 小时 |
| `vectors/scanners.json` | Shell 命令，以及按 `signals.yaml`（`scanners`）规则每个命令必须给出的 `scanner` |
| `vectors/scanner-not-found.json` | 十个 shell 步骤运行后（命令、退出码、输出），以及扫描器是否未安装，依据 `scanners.not_found`（0.7，P3B-1）。未安装时，记录的 `scanner` 为 `null`。答案根据应用自身测试手工编写 |

`index.json` 列出 26 个场景：每个场景测试什么、其检查应触发还是保持静默，以及边界情况在 [phase-3/scenarios.md](../../phase-3/scenarios.md) 中手工算出的值。

## 构建而非捕获

这些录制是**构建**的（`phase-3/lab/synthetic3.py` 和 `checks3.py`），而非从引擎捕获，因为引擎尚未记录 1.3 字段。一旦引擎记录（引擎变更 E17、E18、E25、E26），每个录制将由脚本化运行替换。预期答案不得改变。若改变，则引擎或场景有误，差异即为发现。

## 检查如何自证

`check_golden3.py` 通过两种方式到达汇总：
- 逐轮次参考，用普通代码累加完整轮次；
- 存储查询，对加载到应用自身两张表中的录制各运行一个 GROUP BY。

两者都必须等于预期文件。边界情况也必须等于手工算出的数字。30 个第 1 阶段和 39 个第 2 阶段黄金录制在 1.3 下不变仍有效。