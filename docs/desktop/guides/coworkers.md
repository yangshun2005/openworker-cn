# 选择协作者

选择一个工具和指令契合你要做的工作的智能体。

默认的 **OpenWorker** 协作者适合研究、分析、文档和其他日常工作。专业协作者提供更聚焦的工作流。你无需为每个协作者单独安装应用。

<div class="app-screenshot screenshot-coworkers">

[![协作者设置界面将默认的 OpenWorker、代码和安全协作者分组显示。](images/coworkers.jpg)](images/coworkers.jpg)

</div>

*已安装并启用的协作者会出现在新建会话选择器中。截图展示的是本安装的选择，并非要求启用每个协作者。*

## 查找并启用协作者

打开 **Settings → Coworkers**。阅读描述，使用 **Configure** 查看其能力和推荐的连接。启用你需要的协作者，然后在开始 **New session** 时选择它。

| 协作者 | 用途 |
|---|---|
| OpenWorker | 日常任务、研究、分析、脚本和交付物 |
| Code | 在代码仓库中工作，包括修改和验证 |
| Security Coworker | 调查应用代码和密钥发现 |
| Dependency Audit Coworker | 审查有漏洞的依赖和针对性升级 |
| Cloud Posture Coworker | 审查基础设施配置和云暴露面 |

可用性因安装而异。已安装的专业协作者可能需要先启用才会出现在选择器中。内部或实验性角色不会自动包含在公开发布版本中。

## 为协作者提供正确的上下文

当角色需要时，选择一个工作文件夹。只启用任务所需的连接服务。推荐的连接会说明它能解锁什么；这并不代表同意使用该服务上的所有操作。

从目标和明确边界开始：

```text
Compare the three proposals in this folder. Recommend one, explain the
trade-offs, and save a short decision brief. Don't contact the vendors.
```

对于代码和安全工作，请包含仓库、预期结果以及如何验证修改。参见 [编码协作者](coding.md) 和 [安全协作者](security.md)。

## 委派与团队

部分协作者可以将工作委派给子智能体。你可能会看到委派活动或关联的工作者会话，作为更大任务的一部分。具备团队能力的角色还可以通过看板和人员配置工作流进行协调。

这些是所选协作者的能力，并非每项任务都必需。审查任何团队提案及其工作者请求的访问权限。委派不会使智能体的消息等同于你的批准。

## 安装你信任的协作者

**Install a coworker** 接受支持的 GitHub、本地文件夹或 ZIP 来源。启用前，检查该角色的指令、工具、技能和请求的连接。

协作者指令会影响一个能以你授予的访问权限行动的智能体。将第三方角色视为你必须信任和理解的东西，即使其包中包含的是指令而非可执行插件代码。

如需可复用的指令而不新建角色，参见 [技能与记忆](skills-memory.md)。