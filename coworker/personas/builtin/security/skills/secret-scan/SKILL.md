---
name: secret-scan
description: 用 gitleaks 排查已提交的密钥，并推动安全轮换
---
找出已提交的凭据，完成轮换与移除——全程不让自己进一步暴露它们。

绝对规则：绝不打印密钥的值——输出、笔记、待办项、提交或 PR 中都不行。每个命中一律写作“<类型> in <文件>:<行号> (commit <短 SHA>)”。

1. 检查工具：`gitleaks version`。若缺失，不要跳过本次扫描，也不要中止审查——用 `request_tool("gitleaks", …)` 申请。若用户拒绝，或其平台没有固定构建，退回步骤 2b，并在报告中说明本次排查为手动。
2. 扫描工作区和历史——历史最关键：在 HEAD 中删除的密钥仍存活于每个克隆中，也最令用户意外。
   a. 有 gitleaks 时：
      `gitleaks detect --source . --report-format json --report-path /tmp/gitleaks.json`
   b. 没有时，手动完成同样的工作，并说明这一点：
      - 工作区：`git grep -nIE '(api[_-]?key|secret|token|password|BEGIN [A-Z ]*PRIVATE KEY|AKIA[0-9A-Z]{16}|sk_(live|test)_[0-9a-zA-Z]{16,}|xox[baprs]-)'`
      - 历史（含此后删除的文件）：`git log -p --all -S 'AKIA' --pickaxe-all`
        和 `git log --diff-filter=D --name-only --pretty=format:%h -- '*.env*' '*credential*' '*secret*'`，
        再用 `git show <sha>^:<path>` 读取被删除的内容。
      - 读到的内容先经脱敏再进入记录，例如
        `sed -E "s/[A-Za-z0-9_\\-]{16,}/[REDACTED]/g"`——不打印规则仍然适用。
3. 结合上下文逐条研判命中：
   - 真实凭据、测试夹具，还是示例占位符？说明是哪种及理由。
   - 真实凭据：它授予什么访问权限，是否可能仍然有效？
4. 对每个真实密钥，按此顺序处理：
   a. 先轮换——明确告诉用户在哪里吊销/轮换（服务商控制台页面或 CLI 命令）。轮换优先于移除：只重写历史而不轮换是虚假的安心。
   b. 从代码中移除：迁移到环境变量或项目的密钥存储，与代码库现有的配置方式保持一致。
   c. 防止复发：为本地密钥文件添加/扩展 `.gitignore`，并提供 `.gitleaks.toml` 基线及 pre-commit Hook。
   d. 历史清除（git filter-repo/BFG）具有破坏性且会重写共享历史——说明取舍，仅在用户明确要求时执行。
5. 交付：命中清单（类型 · 位置 · 判定 · 轮换状态）、清理分支/PR，以及你添加或建议的防护配置。