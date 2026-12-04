# 版本与安装

npm 会安装 SDK 及其所需的原生运行时。

## 已发布的包

2026 年 11 月 13 日验证：

| 包 | 版本 | 用途 |
| --- | --- | --- |
| `@openworkerai/harness-sdk` | **0.1.0-beta.4** | TypeScript/Node 客户端 |
| 匹配的平台运行时 | **0.1.0-beta.3** | Rust harness 可执行文件；由 npm 自动选择 |
| `@openworkerai/openworker-harness-builder` | **0.1.0-beta.7** | 应用构建技能安装器 |

使用 `npm install @openworkerai/harness-sdk` 安装，或在末尾追加
`@0.1.0-beta.4` 锁定此版本。保持 npm 可选依赖启用，并
提交你的 lockfile。支持 Node.js 20+；完整的 Desktop/Web 示例
需要 **22.12+**。原生包覆盖 macOS、Windows 以及 ARM64
和 x64 上的 glibc Linux。Alpine/musl 不在这些目标之列。

客户端 beta.4 更新了文档；可执行代码和声明与
beta.3 一致。其原生依赖仍为 beta.3。不要仅凭
客户端版本替换该二进制文件。设置了 `OPENWORKER_EXECUTABLE` 的应用
必须提供其已安装客户端所需的运行时。

Builder beta.7 面向 SDK beta.4。安装器将其测试过的 SDK 版本记录在
`references/installation.json` 中。技能版本独立于 SDK 推进。
之前的 `build-with-sdk-skills` 包和 `openworker-apps` 技能名已
废弃。请使用[当前安装器](../../../skills/README.md)。

## 本版本包含的内容

当前运行时包含原生用户附件、独立子代理、
感知尝试的流式传输、提供商用量/缓存支持以及可选录制。
其 API 参见[附件](attachments.md)、[委派](subagents.md)、
[流式传输](streaming.md) 和[可观测性](observability.md)。
远程服务也必须声明相应的能力。

应用工具图像和按会话的审查者指导有各自的能力
检查。这些指南说明了限制；GitHub `main` 中的功能不会自动
在每个旧包或自定义主机中可用。

## 从源码构建 Rust

npm 发布不是 crates.io 发布。Rust 请使用锁定的 Git 依赖。
本文档修订版使用以下源码修订：

```toml
[dependencies]
openworker-sdk = { git = "https://github.com/andrewyng/openworker.git", rev = "4af48474" }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
futures-util = "0.3"
anyhow = "1"
```

纯文本的进程内代理不需要单独的辅助程序。如果你选择的工具或
执行模式需要辅助程序，请从同一修订构建：

```sh
cargo build --manifest-path harness/Cargo.toml --locked --release \
  -p openworker-sdk --bin openworker-harness
```

在锁定的检出目录中运行该命令。需要时通过 harness builder
提供生成的绝对路径。仓库中的 Rust 示例使用本地
路径依赖；保持 SDK 和辅助程序的源码修订一致。

## 示例与源码链接

网站源码抽屉包含使用本指南构建的示例快照。
完整的 TypeScript 示例锁定已发布的 npm 包并自动解析其
运行时。GitHub 链接通常显示当前开发源码；
复现已发布示例时，请使用锁定的检出或打包的技能。

对于 TypeScript 桌面打包，将运行时放在 ASAR 之外的应用资源中。
在目标操作系统上构建和测试，包括其签名要求。
可运行路径参见 [Desktop](desktop.md) 或 [Web](server.md)。

## 升级应用

1. 备份持久状态。
2. 更新 SDK 并使用其选定的运行时；同时更新显式/自定义可执行文件。
3. 打开现有状态前，遵循[存储升级](upgrades.md)。
4. 对于服务，排空并协调 API/worker 升级。
5. 恢复已保存的对话，检查应用的提供商、工具和文件。

协议协商不会使任意 SDK/主机版本可互换。
使用穷尽事件匹配的 Rust 用户可能需要处理新变体；
`RunEvent::TextDelta` 承载助手输出。参见[流式传输](streaming.md)。