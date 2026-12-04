# 黄金测试，第 2 阶段

*编写于 2026-11-02，依据 [recording-format.md](../../recording-format.md) 1.2 和 [signals.yaml](../../signals.yaml) 0.3；2026-11-03 为 signals 0.4（新增 S2-17d）和 0.5 重建，2026-11-04 为 0.6 和 0.7 重建（0.7 仅改动此处的版本号）：只有版本号和 `not_checked` 下两个新的轮次检查（`wake_capped`、`watchdog_nudged`）变了，因为 1.2 格式的录制没有 `wake`。录制内容未变，在 1.3 下仍然有效。由 `phase-2/lab/make_golden2.py` 生成，由 `phase-2/lab/check_golden2.py` 校验。*

## 这是什么

**背景。** 两个引擎必须在同一轮次发现相同的问题，并且必须把相同的参数转换成相同的哈希。本文件夹对两者都做了固定。把每个 `recording.json` 喂给引擎的 Issues 检查，必须精确输出 `expected-issues.json`。把每个向量喂给其哈希或掩码代码，必须精确输出预期的字节。

| 文件 | 内容 |
|---|---|
| `<id>/recording.json` | 一个轮次，格式为 1.2 录制，`{"turns": [...], "steps": [...]}`。它符合 [recording-format.schema.json](../../recording-format.schema.json) |
| `<id>/expected-issues.json` | 检查必须输出的内容：`fired`（检查项，以及它指向的每个步骤的 `seq`）、`fine`、`not_checked`、警告数量，以及 `signals.yaml` 版本 |
| `index.json` | 场景列表：每个场景测试哪个检查项，以及它应当触发、保持安静还是不运行 |
| `vectors/hashes.json` | `args_hash` 用例，每个包含其值、其 RFC 8785 规范 JSON 和其 6 位十六进制哈希；计划项哈希 |
| `vectors/masking.json` | 规则 R4 用例：被掩码的密钥（模式和存储值），以及按字符边界截断到 8 KB |

共有 **39 个场景**，S2-01 到 S2-19 及其对应的干净版本。每个场景在 [phase-2/scenarios.md](../../phase-2/scenarios.md) 中有文字描述。

## 构建而非捕获

与 `golden/phase1/` 不同，这些录制是**构建**出来的——由人工规则（`phase-2/lab/synthetic.py`）从场景生成，而非从引擎的脚本化运行中捕获。引擎目前还不会记录 1.2 字段。一旦能记录（引擎变更 E8a），每个场景将在脚本化模式下通过引擎运行，其录制将替换构建的版本。其预期问题不得改变。如果改变了，要么引擎错了，要么场景错了，差异即为一个发现。

## 字节精确规则

- **`args_hash`** 是 SHA-256 对参数规范 JSON 的 UTF-8 编码取前 6 个十六进制字符。规范 JSON 是 **RFC 8785 (JCS)**：对象键按其 UTF-16 码元排序，无空白，字符串仅使用必需的转义，数字采用 ECMAScript 形式。Python 的 `json.dumps` 和 Rust 的 `serde_json` 都不是该规则：它们在数字上有差异（`1e-07` 对 `1e-7`，`100.0` 对 `100`）。`numbers` 向量能捕获这一点。
- **计划项的 `h`** 是 SHA-256 对该项自身文本的 UTF-8 编码取前 6 个十六进制字符。它不是 JSON。
- **掩码与截断**（导出规则 R4）按以下顺序执行：
  1. 掩码 8 个字符或以上的存储密钥值，最长的优先。
  2. 掩码 `attributes.yaml` 中的模式（`export.content_switches.masking`）。
  3. 截断到 8,192 字节的 UTF-8，不拆分字符，然后追加 `[cut: N more bytes]`。