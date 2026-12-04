# 为 OpenWorker 做贡献

感谢你帮助改进 OpenWorker。请先阅读 [README](README.md) 了解产品概览和本地开发环境搭建。本指南介绍贡献流程。

## 选择一项改动

开始前先搜索[未关闭的 Issue](https://github.com/andrewyng/openworker/issues)和[未关闭的 Pull Request](https://github.com/andrewyng/openworker/pulls)。查看 Issue 讨论和 PR 列表，确认 Issue 编号或相关代码路径，避免重复正在进行的工作。对于新功能或较大的行为变更，请先在 Issue 中讨论方向：项目有活跃的内部路线图。安全漏洞请按 [SECURITY.md](SECURITY.md) 私下报告。

优先提交聚焦的 PR，包含复现步骤、最小有效修复和回归测试。无关的清理工作放到单独分支。

## 准备你的 Fork

项目元数据和 CI 要求 Python 3.10 或更高版本以及 Node.js 20。引导脚本会从 `PATH` 中挑选最新的 Python 3.10+（依次尝试 `python3.14` 到 `python3`）并打印所选版本；若没有符合条件的版本，它会列出已检查的版本并退出，此时请安装更新的 Python（macOS：`brew install python@3.13`）后重试。桌面端开发需安装 Tauri 2 的平台前置依赖；浏览器 UI 和 Python 测试不需要打包的桌面应用。

在 GitHub 上 Fork 仓库，然后运行：

```bash
git clone https://github.com/<your-user>/openworker.git
cd openworker
git remote add upstream https://github.com/andrewyng/openworker.git
git fetch upstream
git switch -c fix/short-description upstream/main
bash packaging/setup_dev_env.sh
```

Windows 上请使用 WSL 执行此引导流程。Git Bash 目前会创建 `.venv/Scripts/` 布局，脚本无法处理（见 [#9](https://github.com/andrewyng/openworker/issues/9)）。README 说明了如何启动服务器和浏览器 UI；在 `surfaces/gui/` 下运行 GUI 测试或开发前，先执行 `npm ci`。

## 验证改动

迭代时运行窄范围检查，开 PR 前运行相关的完整检查：

| 改动区域 | 聚焦检查 | 完整检查 |
| --- | --- | --- |
| Python 后端 | `.venv/bin/pytest tests/test_relevant_area.py -q` | `.venv/bin/pytest tests -q --cov=coworker --cov-report=term-missing` |
| GUI 逻辑 | `cd surfaces/gui && npm test -- path/to/relevant.test.tsx` | `cd surfaces/gui && npx tsc --noEmit && npm test` |
| GUI 工作流 | `cd surfaces/gui && npx playwright test e2e/relevant.spec.ts` | `cd surfaces/gui && npx playwright install chromium && npm run e2e` |

CI 使用 Python 3.12、Node 20 和封闭式 Playwright 测试套件；Python 任务安装 `.[messaging,dev,bedrock]`。在手动创建的 Windows 虚拟环境中，用 `.venv/Scripts/python.exe -m pytest` 运行 Python 测试。若无法在本地运行某项检查，请在 PR 中说明，并附上实际运行过的检查。

## 提交 Pull Request

1. 将最新的 `upstream/main` 变基或合并到你的分支，解决冲突。
2. 提交聚焦的改动，将分支推送到你的 Fork。
3. 开一个目标为 `andrewyng/openworker:main` 的 PR。关联 Issue，说明故障、修复和验证。
4. 对于可见的 UI bug 和改动，按 README 要求附上前后对比截图。非视觉改动请附简短复现和测试输出，并说明为何不适用截图。
5. 关注 CI 和评审反馈；在同一分支上更新修正。

首次 Fork 的 GitHub Actions 运行可能需要维护者批准。不要把未启动的工作流当作测试通过。