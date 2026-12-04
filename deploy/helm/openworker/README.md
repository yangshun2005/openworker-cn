# OpenWorker chart

部署独立扩缩的 API 和 worker Pod，并配有内部 TLS Service。
需要不可变的 harness 镜像、经过审查的参考配置以及
已有的 Secret 引用。不安装 OpenShell、PostgreSQL、S3、集群
前置条件或证书。不创建公开 Ingress。

配置、已测试的固定版本、安装/升级流程、本地资格验证和生产限制，
请参阅源仓库的 `deploy/helm/README.md`。
此 chart 之外的本地驱动仅供开发使用。API 授权与
工具/沙箱策略仍然相互独立；共享沙箱并非租户隔离。