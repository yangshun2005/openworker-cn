# 可观测性黄金测试

`golden-phase1/` 是 `ocw-context` 仓库中 `docs/observability/golden/phase1/` 的副本：记录格式 1.0 的共享测试，冻结于 2026-10-31。Rust harness SDK 运行同一批文件，因此两个引擎把相同的记录事件折叠成相同的记录。

不要在此处编辑这些文件。格式变更需在 `ocw-context` 中发布新版本（见其 `tracing-spec.md` §12），然后在此处放入该文件夹的新副本。

`tests/test_observability_golden.py` 将每个场景的 `events.jsonl` 重放进记录器，并与 `expected-recording.json` 比对；同时计算屏幕数值（`coworker/observability/calculator.py`），并与 `expected-numbers.json` 比对。

`golden-phase2/` 是 `ocw-context` 中 `docs/observability/golden/phase2/` 的副本：Issues 检查（OB-3）的共享测试，使用 `signals.yaml` 0.3 和记录格式 1.2。每个 `recording.json` 必须通过 `coworker/observability/signals.py` 精确产出其 `expected-issues.json`，且 `vectors/hashes.json` 固定参数哈希（RFC 8785）。`tests/test_observability_issues.py` 负责运行它。`coworker/observability/signals.yaml` 是共享 `docs/observability/signals.yaml` 的副本，此处的 `recording-format.schema.json` 是 1.2 版 Schema；三者适用同一规则：在 `ocw-context` 中修改，然后复制到此处。