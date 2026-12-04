# 在桌面应用中连接模型

在 OpenWorker 桌面应用中，模型访问由你掌控：选择提供商、粘贴密钥、随时切换。开箱即支持：

**OpenAI · Azure OpenAI · Anthropic · Google Gemini · BytePlus Ark · 火山引擎方舟 Agent Plan · Atlas Cloud · Inkling (Thinking Machines) · GLM (Z.ai) · DeepSeek · Kimi (Moonshot) · Qwen · MiniMax · Mistral · Grok (xAI) · Solar (Upstage) · Sarvam · Cohere**——以及聚合器 **OrcaRouter**、**OpenRouter** 和 **Hugging Face Inference Providers**，通过 **Together**、**Fireworks**、**Cerebras** 和 **SiliconFlow** 使用开放权重模型，以及通过 **Ollama**、llama.cpp、vLLM、LM Studio、Jan、Docker Model Runner 或 mlx-lm 使用完全本地模型。

精选模型列表标注了我们已验证可用于工具调用的模型。添加任意模型字符串需自行承担风险。

Azure OpenAI 使用你自己的资源：粘贴其端点和密钥（或设置 `AZURE_OPENAI_API_KEY`），然后将部署名称添加为模型——在 Azure 上，模型 id 就是部署名称。

其他 OpenAI 兼容服务器——网关、代理或未列出的厂商？在 **设置 ▸ 模型与密钥** 中，API 密钥组末尾的 **添加 OpenAI 兼容提供商** 框接受名称、端点和密钥；它会成为独立卡片，其模型以 `<prefix>:<model-id>` 形式选择（前缀由名称派生）。输入模型 id，或在服务器列出模型时从中获取。

OpenRouter 在 **设置 → 模型与密钥** 下有两种方式：**OpenRouter**（API 密钥）接受你粘贴的密钥；**OpenRouter 账户**（订阅）通过浏览器登录并使用你的 OpenRouter 额度——OpenRouter 签发的密钥保留在本机。在远程后端上选择 **使用手动代码** 并粘贴 OpenRouter 显示的代码。每张卡片都是独立提供商，拥有自己的模型，因此断开账户连接绝不会回退到粘贴的密钥。要在 OpenRouter 侧撤销已签发的密钥，请使用 **在 OpenRouter 上管理或撤销密钥** 链接。

## 后续步骤

- [本地模型服务器](local-servers.md)
- [按模型设置](model-settings.md)
- [返回桌面应用演练](../README.md#try-your-first-task)