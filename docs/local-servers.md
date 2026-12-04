# llama.cpp、vLLM、LM Studio、Jan、Docker Model Runner 与 mlx-lm

OpenWorker 可以使用由 [llama.cpp](https://github.com/ggml-org/llama.cpp)、[vLLM](https://github.com/vllm-project/vllm)、[LM Studio](https://lmstudio.ai)、[Jan](https://jan.ai)、[Docker Model Runner](https://docs.docker.com/ai/model-runner/) 或 [mlx-lm](https://github.com/ml-explore/mlx-lm) 提供的模型，模型可运行在本机或其他机器上。在设置 ▸ 模型与密钥中，"在你自己的硬件上"下，每个都是独立的提供商，与 Ollama 并列。填入服务器地址，仅当服务器启动时设置了 API 密钥才需填写密钥。其余信息由 OpenWorker 从服务器读取。

## llama.cpp

用模型文件启动 `llama-server`。它只提供一个模型：

```bash
llama-server -m model.gguf --alias my-model -c 65536 -ngl 99 --port 8080
```

- `--alias` 为模型命名；不指定时，模型 id 就是文件路径。
- `-c` 设置上下文大小。服务器运行期间 OpenWorker 无法更改；设置页会显示该值，并据此调整自动压缩。
- 工具调用依赖模型的聊天模板（`--jinja`，默认开启）。模板不支持工具的模型无法执行智能体任务。
- Ollama 下载的模型文件可直接提供；`~/.ollama/models/blobs` 下的文件就是 GGUF。

默认地址为 `http://localhost:8080`。

## vLLM

vLLM 运行在带 NVIDIA GPU 的 Linux 上，因此通常位于另一台机器：

```bash
vllm serve nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4 \
    --enable-auto-tool-choice --tool-call-parser qwen3_coder --reasoning-parser nemotron_v3 \
    --max-model-len 65536 --host 0.0.0.0 --port 8000
```

- `--enable-auto-tool-choice --tool-call-parser <name>` 开启工具调用。缺少它们时，协作者无法使用该服务器；OpenWorker 连接时会检查并提示，同时给出需要添加的选项。解析器名称取决于模型；Hugging Face 上的模型卡片会给出（上面一行是 NVIDIA 为 Nemotron 3.5 Lightning 提供的）。
- `--max-model-len` 设置上下文大小，设置页会显示该值并用于自动压缩。
- 模型 id 即其 Hugging Face 名称。

默认地址为 `http://localhost:8000`。

## LM Studio

在 LM Studio 应用中下载模型，然后从 Developer 标签页或使用 `lms server start` 启动服务器。所有已下载的模型都会列出；首次请求指定某个模型时，LM Studio 会加载它。

- 模型 id 即其 LM Studio 目录名称，例如 `qwen/qwen3-coder-30b`。
- 上下文大小是 LM Studio 加载模型时使用的值（其自身列表会报告）；模型加载前，显示的是训练窗口大小。
- 仅当你在应用中启用了密钥时才需要填写。

默认地址为 `http://localhost:1234`。

## Jan

在 Jan 应用中下载模型，然后进入设置 ▸ 本地 API 服务器，选择模型并点击启动服务器。Jan 监听 `127.0.0.1:1337`，在 `/v1` 下提供 OpenAI API。

- 仅当你在服务器配置中设置了密钥时才需要填写。

默认地址为 `http://127.0.0.1:1337`。

## Docker Model Runner

在 Docker Desktop 中开启 Model Runner（设置 ▸ AI），启用 TCP 主机访问，然后拉取模型：

```bash
docker model pull hf.co/<repo>:<quant>
```

- OpenAI API 在端口 12434 的 `/engines/v1` 下提供；输入 `http://localhost:12434` 或 `http://localhost:12434/engines` 均可。
- 模型 id 即你拉取的名称（`hf.co/...` 或 `ai/...`）。

默认地址为 `http://localhost:12434/engines`。

## mlx-lm

mlx-lm 运行在 Apple silicon 上：

```bash
pip install mlx-lm
mlx_lm.server --model mlx-community/<repo>
```

- 它监听 `127.0.0.1:8080`，与 llama.cpp 端口相同。若两者同时运行，请将其中一个换到其他端口，例如 `mlx_lm.server --port 8081`，并填入该地址。
- 模型 id 即启动时使用的仓库名。

默认地址为 `http://127.0.0.1:8080`。

## 在 CLI 中

模型 id 格式为 `<provider>:<id>` —— `llamacpp:<id>`、`vllm:<id>`、`lmstudio:<id>`、`jan:<id>`、`docker:<id>` 或 `mlx:<id>`：

```bash
openworker run --model llamacpp:my-model --prompt "..."
```

## 按模型设置

最长回复、采样、思考与自动压缩按模型设置，与其他提供商相同；参见[模型设置](model-settings.md)。这些服务器的上下文大小在服务器启动时（或在 LM Studio 中加载模型时）设定，因此 OpenWorker 只显示该值，不进行设置。