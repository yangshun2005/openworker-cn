# 创建你的第一份会议简报

把三份简短的会议记录整理成一份可审阅、可保存、可完善的简报。

你将让 OpenWorker 识别决策、待定问题和后续步骤，然后把结果保存为 `brief.md`。本任务使用本地文件和所选模型，无需连接 Slack、电子邮件或其他服务。

## 设置模型

下载并打开适用于 [macOS](https://download.openworker.com/mac) 或 [Windows](https://download.openworker.com/windows) 的 OpenWorker。

在初始设置中，选择模型提供商并连接。如果已打开应用，请使用 **Settings → Models & Keys**。你可以使用自己的云提供商密钥，或本地模型服务器（如 Ollama）。本地模型需支持工具调用才能完成本练习。

在消息编辑器中选一个已连接的模型。本任务可跳过连接其他应用，也无需登录 OpenWorker 账户。

## 打开示例文件夹

[下载示例会议记录](../samples/meeting-notes.zip) 并在电脑上解压 ZIP。将三个 Markdown 文件放在同一个 `meeting-notes` 文件夹中。这些是为本指南虚构的记录。

| 文件 | 内容 |
|---|---|
| `01-kickoff.md` | 发布目标、范围和初始决策 |
| `02-design-review.md` | 设计反馈、无障碍问题和负责人 |
| `03-launch-check.md` | 就绪检查、遗留问题和后续步骤 |

使用默认 **OpenWorker** 协作者启动 **New session**。在起始视图中选择 **Analyze the files in a directory**，然后选择解压后的 `meeting-notes` 文件夹。启用 **Allow writing (read-write)** 并选择 **Add**，以便 OpenWorker 在此保存简报。

快捷方式可能预填一条建议消息。请用下面的请求替换它。发送前，在编辑器的模式菜单中选择 **Ask for approval**。

<details>
<summary>已在对话中，或看不到快捷方式？</summary>

打开会话的 **Access** 部分，选择 **Give access to a folder…**，选择 `meeting-notes`，启用 **Allow writing (read-write)** 并选择 **Add**。返回编辑器并选择 **Ask for approval**。

本练习请使用此示例文件夹，以便智能体获得所需上下文，同时不访问无关文档。

</details>

## 请求生成简报

粘贴以下请求并发送：

```text
Read the three meeting notes in the meeting-notes folder I shared.

Create a concise brief with:
- the launch goal and decisions made;
- open questions and risks;
- next steps, with an owner and due date when the notes provide one.

Say when an owner or date is missing. Include the source filename for
each decision and next step so I can check it.

Save the result as brief.md in that same meeting-notes folder. Leave
the original notes unchanged. Ask before writing the brief, and do not
send it anywhere or connect to any other service.
```

此请求的关键部分是**结果**、**源材料**、**目标位置**和**边界**。你自己的任务也可沿用此模式。

## 审阅建议的操作

跟随 OpenWorker 读取记录时的工具活动。读取可能不需要审批卡。如果它提问，请在对话中回答。

当写入或命令需要审批时，检查它将做什么。本任务预期的更改是在解压后的 `meeting-notes` 文件夹中新建 `brief.md`。如果路径和内容与请求一致，请批准该操作。如果它提出无关更改，请拒绝并说明应更改什么。

如果没有出现审批卡，请检查当前模式和已保存的权限。在提示中要求审批只是表达偏好；应用的模式和权限规则决定操作如何被审阅。

## 检查完成的文件

使用 Finder 或文件资源管理器打开 `meeting-notes` 文件夹中的 `brief.md`。你可以用文本编辑器阅读 Markdown 文件。显示“已保存”的消息不能替代检查文件。

简报应包含示例记录中的以下细节：

- 首个发布版本是**只读预览**；编辑功能推迟。
- **Priya** 负责键盘导航修复，截止**周四**。
- **Sam** 负责冒烟测试，截止**周五**。
- 支持交接仍缺负责人，发布日期尚未确认。

检查源文件名，并确认原始记录未更改。措辞和格式会因所用模型而异。

## 在同一会话中完善

继续发送后续请求：

```text
Make the brief easier to scan. Put the next steps in a table, and mark
anything without an owner or due date as “Needs a decision”. Update
only brief.md in the meeting-notes folder, and ask before changing it.
```

审阅建议的编辑并重新打开文件。会话保留之前的对话，因此你可以完善工作而无需重复完整请求。

<details>
<summary>如果任务卡住</summary>

- **无法发送消息：** 检查是否已连接提供商并选择了模型。
- **无法读取记录：** 检查 ZIP 是否已解压，且解压后的文件夹出现在会话的 Access 部分。
- **写入被拒绝：** 检查此文件夹是否具有读写权限，模式是否为 Ask for approval，而非 Discuss 或 Plan。
- **回复只出现在聊天中：** 让 OpenWorker 将 `brief.md` 保存到共享的 `meeting-notes` 文件夹，然后查找审批请求。
- **本地模型描述了工具但不使用：** 选择支持工具的模型并检查其服务器配置。

报告问题时，请包含操作系统、应用版本、模型/提供商和脱敏后的错误消息。切勿包含 API 密钥或私人记录内容。

</details>