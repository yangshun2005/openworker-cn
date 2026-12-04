# 模型设置

每个模型可以有自己的设置：加载多少上下文、最长回复、是否思考、采样参数，以及何时压缩对话。桌面应用在模型的设置对话框中配置，CLI 读取同一个文件。

## 存放位置

OpenWorker 状态文件夹中的 `model_config.json`，以模型 id 为键：

```json
{
  "ollama:nemotron-3.5-lightning:30b": {
    "context_size": 65536,
    "max_output_tokens": 16000,
    "thinking": true,
    "temperature": 1.0,
    "top_p": 0.95,
    "compaction_threshold_pct": 0.8,
    "default": true
  }
}
```

| 设置 | 作用 |
|---|---|
| `context_size` | 本地模型加载的窗口大小。对 Ollama，每次请求都作为 `num_ctx` 发送。它也决定自动压缩的规模。对于矩阵未列出的云模型，它只决定压缩规模。 |
| `max_output_tokens` | 最长回复，作为 `max_tokens` 发送。 |
| `thinking` | 开或关，适用于带思考开关的模型（Ollama 的 `think`）。 |
| `reasoning_effort` | 推理强度级别，适用于带强度级别的模型（`low`、`medium`、`high`）。 |
| `temperature`、`top_p` | 采样参数。 |
| `compaction_threshold_pct` | 何时压缩，以窗口占比表示（0.10 到 0.95）。覆盖此模型的机器级设置。 |
| `default` | 新会话启动所用模型上为 true。只有一个模型有此标记。 |

未保存的设置依次回退到模型推荐值，再到提供商自身的默认值。

## 推荐设置

`coworker/providers/recommended_models.json` 保存每个模型的推荐设置，取自模型厂商自己的规格卡和指南，每条都附来源链接。模型按去掉提供商前缀的名称匹配，因此 Ollama 标签和 vLLM 模型名会命中同一条目。若规格卡对推理和工具调用给出不同值，表中采用工具调用的值。

要新增或修改条目，在 git 中编辑该文件。每条包含：

- `match`：名称模式（`*` 通配符），按顺序检查。
- `context_max`：模型训练时的窗口。
- `context_for_agents`：厂商建议用于 agent 工作的窗口。
- `max_output_tokens`、`thinking`（`available`、`default`）、`sampling`。
- `source`：值的来源。

## 本地模型的上下文大小

没有保存的 `context_size` 时，OpenWorker 根据本机模型加载所用内存（NVIDIA 显卡显存，否则系统内存）选择窗口：16 GB 以下 16K，32 GB 以下 32K，64 GB 以下 64K，以上 128K，且不超过模型自身上限。Ollama Modelfile 中固定的 `num_ctx` 会保留。`OPENWORKER_OLLAMA_NUM_CTX` 可限制以上任一值。

## 运行时

`openworker run` 读取其模型已保存的设置，除非指定 `--isolated`。运行时的标志（`--max-output-tokens`、`--reasoning-effort`）优先于已保存的值。

## API

- `GET /v1/settings/model-config?model=<id>`：当前生效的设置，每项附带来源（`user` 或 `recommended`），以及推荐值。
- `POST /v1/settings/model-config`，载荷 `{"model": "<id>", "values": {...}}`：保存。值为 `null` 会移除该设置。
- `POST /v1/settings/model-config/remove`，载荷 `{"model": "<id>"}`。