# 连接模型

在 OpenWorker 中使用你选择的提供商、账户或兼容的模型服务器。

打开 **Settings → Models & Keys**。提供商分为三类：运行在你硬件上的模型、支持的账户订阅、API 密钥提供商。用 **Search providers…** 搜索，或展开其余提供商找到你的。

<div class="app-screenshot screenshot-models">

[![Models & Keys 显示本地模型服务器、支持的账户连接和 API 密钥提供商。](images/models.jpg)](images/models.jpg)

</div>

*截取自 macOS 上的桌面应用。提供商可用性和模型列表可能变化；打开图片可放大查看。*

## 使用 API 密钥连接

1. 选择你的提供商，例如 Anthropic、OpenAI、Gemini、OpenRouter、Together 或 Fireworks。
2. 在提供商的设置表单中输入 API 密钥。不要把密钥放进对话消息。
3. 使用表单中的测试/连接操作，解决所有错误后再继续。
4. 选择你想在对话中使用的模型。

模型访问由提供商提供并计费。连接密钥与登录 OpenWorker 账户是两回事。提供商已连接不代表它提供的每个模型都支持工具、图片或 PDF。

## 使用支持的账户连接

部分提供商卡片支持通过浏览器登录，而无需粘贴 API 密钥。按该卡片提供的流程操作。账户连接和 API 密钥连接是两种独立身份，即使使用同一提供商也是如此。

例如，**OpenRouter account** 使用浏览器账户流程，而 **OpenRouter** 接受密钥。检查你所选模型上显示的提供商和账户。订阅支持取决于提供商和你安装的版本；订阅不意味着可通过每个 API 无限使用。

## 添加自定义端点

对于实现了受支持 OpenAI 兼容 API 的厂商或公司网关，在 API 密钥分组中找到 **Add an OpenAI-compatible provider**。提供名称、端点和网关所需的凭据。端点支持时获取模型列表，否则手动输入模型 ID。

对于 Azure OpenAI，使用其提供商表单，填入资源端点和密钥。模型 ID 即你的 Azure 部署名称。

兼容性仍然重要。在依赖自定义提供商执行智能体任务前，先测试简短回复和简单工具任务。仅文本回复成功不能证明工具调用可用。

## 为对话选择模型

编辑器中的模型选择器使用 **Models & Keys** 中启用的模型。发送请求前先选择模型。你可以为后续消息更改选择；此前的用量仍关联到产生它的模型。

打开模型设置可调整其支持的选项，例如 **Longest reply**、thinking/effort 和 **Auto-compact**。选项因模型和服务器而异。提高回复上限不会增大模型的上下文窗口。

<details>
<summary>提供商已连接，但我的模型未列出</summary>

检查 **Select what shows up for sessions**，并用 **Pick a model…** 添加。确认模型 ID 和账户访问权限。对于远程对话，检查[远程机器的提供商](run-location.md)，而不只是你笔记本上的提供商。

</details>

下一步：[运行本地模型](local-models.md)或[用已连接的模型试用任务](first-task.md)。