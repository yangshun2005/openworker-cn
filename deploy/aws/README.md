# AWS 部署开发工具

本目录包含实验性的、按账户隔离的部署与清理辅助工具，以及用于在 AWS 上测试服务的测试夹具。这些脚本不是通用的生产安装程序。部分脚本有意绑定到特定的自有实验；使用前请检查其配置和所有权校验。

应用部署请先阅读 [AWS 指南](../../docs/harness/guides/aws.md) 和 [ows CLI](../../harness/service-cli/README.md)。身份配置与工作负载权限相互独立。请使用经过审查、按项目隔离的身份，并明确指定账户/区域；不要为 agent 工作负载授予安装程序凭据。

## 本地检查

确定性测试无需开通云资源，即可验证所有权校验、夹具验证、有界清理和报告处理：

```sh
node --test harness/task-desk/server.test.mjs deploy/aws/cleanup.test.mjs deploy/aws/qualification.test.mjs deploy/recovery/backup.test.mjs
```

实际执行还需要已认证的 AWS 访问权限、自有部署、经过审查的权限、预算/过期控制以及独立的清理路径。本地测试无法建立这些前提条件。不要对共享/客户资源运行清理或开通命令。

## 文件与报告

基础设施模板、镜像构建器和工作负载夹具保留在使用它们的代码旁。运行时凭据、Terraform 状态和生成的报告应放在私有且被忽略的状态目录中。切勿提交这些输出。可复用的容器和 Helm 配置参见[服务部署](../service/README.md)。