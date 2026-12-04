---
name: iac-scan
description: 用 trivy config 扫描 Terraform/IaC，并在代码中修复真正重要的问题
---
扫描仓库的基础设施即代码，把发现的问题转化为最小、安全的 Terraform 变更。

1. 选择扫描器（按此顺序——若都未安装，也不能跳过扫描）：
   - `trivy config . --format json -o /tmp/iac.json`（也覆盖 Dockerfile/k8s）
   - 若仓库已在用 checkov：`checkov -d . -o json > /tmp/iac.json`
   - 两者都未安装：用 `request_tool("trivy", …)` 申请 trivy。若用户拒绝，则按第 2 步的暴露清单人工审查 Terraform，并在报告中说明本次为人工扫描。
   不要建议 tfsec——它已弃用；`trivy config` 是其继任者。
2. 按真实暴露面分级，逐个发现项阅读周边 Terraform：
   - 优先处理可被互联网访问的（0.0.0.0/0 入站、公开桶/ALB）。
   - 其次处理身份影响范围（通配符 IAM、过宽的 assume-role 信任）。
   - 最后处理加密/日志规范。
   把看起来是有意为之的配置（公开网站桶、堡垒机安全组）标记为"有意为之？"，先询问而非自动修复。
3. 在资源**定义**所在的模块中修复（沿模块来源追溯），遵循仓库的 Terraform 风格——变量、locals 和标签都按代码库现有写法来。
4. 验证每处变更：对改动文件运行 `terraform fmt`，条件允许时再运行 `terraform init -backend=false && terraform validate`。用户能运行时，在 PR 中附上 `terraform plan` 输出——绝不要运行 `terraform apply`。
5. 交付：按暴露面排序的发现项表格（资源 · 问题 · 结论 · 操作）、修复分支/PR，以及待人工决策的"有意为之？"项。仅对团队明确接受的发现项，提供固定版本的扫描器配置（如带说明的 `.trivyignore`）。