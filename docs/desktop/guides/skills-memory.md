# 技能与记忆

教给同事一套可复用的工作流，并保留你希望同事记住的偏好。

技能、已保存的记忆和对话历史解决的是不同问题。技能描述**如何完成一项任务**。记忆存储有用的持久偏好。对话记录**该任务中发生了什么**。

## 用技能承载可复用的指令

打开 **Settings → Skills**，查看和管理所选机器上可用的技能。技能可以描述一套工作流，例如准备周报、审阅文档或遵循团队的写作规范。

使用现有的创建/安装控件，或让同事帮你起草一个技能：

```text
Help me create a weekly-status skill. Use decisions, progress, risks
and next steps as the sections. Keep the report under 300 words and
never send it automatically. Show me the instructions before saving.
```

在接受技能前，先审阅其指令和附带文件。安装第三方指令可能让 agent 以你授予的权限行事；请只使用你信任的来源。

## 权限单独管理

技能不会授予账号、文件夹或发布权限。写作技能可以描述如何发送报告，但实际发送仍遵循对话的授权、工具权限和审批模式。

应用构建技能是面向使用 [Harness SDK](https://openworker.com/docs/sdk/) 的开发者的另一套工作流。使用 Desktop App 技能并不需要它。开发者可以用 `--agent openworker` 将其安装到本应用，这会把它加入项目的 `.coworker/skills` 文件夹；加上 `--global` 则加入应用自身的技能文件夹；之后它会出现在 **Settings → Skills** 中。

## 审阅已保存的记忆

打开 **Settings → Memory** 查看已存储的偏好和你的持久指令。在启用的情况下，**Remember new things about me** 允许保存对话中有用的长期细节。检查、编辑或删除错误或不再需要的条目。

关闭新保存并不一定能阻止已有记忆被使用。如果你不希望未来对话使用某些已保存条目，也要将其删除。即使已保存条目被修改，已打开的对话仍可能保留早先的上下文。

避免将凭据或其他机密存为记忆。偏好可能成为未来模型上下文的一部分，包括发送给云服务提供商的上下文。

## 在远程机器上

检查 Settings 中选中的机器。技能和记忆是按机器隔离的；不要假设本地编辑已同步到所有地方。远程管理支持因功能和版本而异。如果设置页面引导你前往该机器上的对话，请走那条路径，不要误改笔记本上的设置。