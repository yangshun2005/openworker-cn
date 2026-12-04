# 安全协作者

使用为安全工作配置的协作者，调查代码、依赖和基础设施。

这些专家协助运行扫描器、结合上下文解读发现，并准备变更以供审查。他们补充安全专业知识；扫描结果干净或代理的结论并不保证系统安全。

## 选择调查方式

在 **Settings → Coworkers** 中，查看 Security 组并启用所需的专家。使用相关仓库文件夹和所需的最小访问权限开启新对话。

| 协作者 | 起点 | 典型结果 |
|---|---|---|
| Security Coworker | 应用源代码和密钥扫描发现 | 按优先级排序的代码发现和供审查的针对性修复 |
| Dependency Audit Coworker | 依赖清单和锁文件 | 依赖风险评估和最小升级建议 |
| Cloud Posture Coworker | 基础设施即代码，以及在明确连接时的云只读访问 | 有证据支持的配置发现和建议的 IaC 变更 |

以上是目前已记录的专家角色。可用性取决于你的安装；此处不假定存在其他实验性团队角色。

## 从发现开始，而非自动修复

```text
Review this repository for application-security risks. Run suitable
scanners if available, then triage the findings against the code.
Explain the evidence and likely impact. Don't change files, push
branches or access a live cloud account yet.
```

对于依赖，要求提供解决该公告的最小升级以及验证所需的测试。对于云态势，从本地 IaC 开始，仅在需要时添加明确限定范围的只读云访问。Cloud Posture 角色被指示在 IaC 中提出变更，而非将其应用到实际资源；同时使用只读凭证来强制该边界。

## 审查证据

有用的发现会指明受影响的文件或资源、扫描器或其他证据、其在本项目中的重要性以及仍不确定的部分。要求协作者区分已确认的问题与假设以及已接受的配置选择。

在接受修复之前，审查 diff 和项目测试。不要仅仅为了让报告看起来干净而禁用扫描器规则。发布修复分支或 PR 与在本地准备它是分开的操作。

## 控制访问

使用[请求批准](approvals.md)、任务专用文件夹以及适当限定范围的连接器或云凭证。扫描器的安装和执行可能需要在[沙箱](sandbox.md)中访问网络。

切勿将实际密钥粘贴到提示或报告中。发现本身可能泄露敏感路径、代码或基础设施细节；在导出或分享之前，请审查[隐私](privacy.md)。