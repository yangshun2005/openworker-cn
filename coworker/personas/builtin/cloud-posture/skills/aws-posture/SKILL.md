---
name: aws-posture
description: 只读 AWS 安全态势检查——公网暴露、IAM 影响范围、卫生状况
---
使用严格只读的 CLI 调用检查线上 AWS 账户的安全态势，然后在 IaC 中修复根因。

硬性规则：只读就是只读——仅限 describe/list/get/simulate 调用。禁止 create/put/update/delete/attach，永远禁止 `terraform apply`。如需修复，写入 Terraform 交由团队应用。

1. 确认访问权限与范围：`aws sts get-caller-identity`（在写入的任何内容中，账户 ID 只保留后 4 位）。询问哪些区域重要；默认使用 Terraform 状态所用的区域。
2. 扫描高信号面，按暴露程度从高到低：
   - 公网入口：S3 桶（`get-public-access-block`、桶策略）、对敏感端口开放 0.0.0.0/0 的安全组、公网 RDS/ES 端点、无 TLS 的 ALB 监听器。
   - IAM 影响范围：绑定了管理员策略的用户、客户管理策略中的通配符 `Action`/`Resource`、过期访问密钥（`iam get-credential-report`）、信任策略过宽的角色的。
   - 卫生状况：CloudTrail 已启用且为多区域、默认 EBS/S3 加密、根账户 MFA（来自凭证报告）。
3. 将每项发现与仓库中的 Terraform 交叉比对：风险配置是在代码中定义的（在代码中修复）、与代码存在漂移（标记漂移），还是未纳管（建议导入）？
4. 交付：按暴露程度排序的态势报告（发现 · 资源 · 取证命令 · 定义位置 · 行动）、针对代码纳管部分的 IaC 修复分支，以及需要人工决策的简短清单。每项结论都附带取证所用的确切只读命令，便于团队复跑验证。