# Agent Sandbox 引导源

agent-sandbox-v1.0.6.yaml 是来自 Kubernetes SIGs Agent Sandbox v1.0.6 的未修改核心安装清单，依据 Apache License 2.0 分发。其许可证见 LICENSE.agent-sandbox。

来源：https://github.com/kubernetes-sigs/agent-sandbox/releases/tag/v1.0.6
SHA-256：b995db5839f2bdca3a24b8bbefdec405df662d6dd223eec8f5dc74098c974231。

离线 OWS 导出器会替换本地资格验证中使用的 ARM64 控制器镜像摘要，并为受信任的平台/服务组件追加加密、带所有权标记的 EBS 存储和策略。它不会扩大不受信任的 OpenShell 工具沙箱的命名空间或网络策略。全新 EKS 引导和严格 CNI 强制执行仍需实时云资格验证。