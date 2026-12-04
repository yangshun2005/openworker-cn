---
name: dependency-audit
description: 扫描锁文件中的易受攻击依赖，并按真实可达性分级
---
审计项目依赖，区分哪些可被利用、哪些是噪音。

1. 识别项目使用的生态（package-lock.json / pnpm-lock.yaml / yarn.lock、
   requirements*.txt / uv.lock / poetry.lock、go.sum、Cargo.lock、pyproject）。
2. 选用已安装的扫描器（先检查；安装前先询问）：
   - `osv-scanner --lockfile <每个锁文件> --format json`（跨生态最佳）
   - `npm audit --json` / `pip-audit -f json` / `trivy fs --scanners vuln . -f json`
3. 跨扫描器去重公告（按公告 id + 包名去重），再逐个读代码分级：
   - 直接依赖还是传递依赖？（`npm ls <pkg>`、`pipdeptree -r -p <pkg>` 或 grep 导入）
   - 易受攻击的功能在这里是否真的被用到？grep 受影响的 API；
     仅用于开发工具的不可达公告，无论 CVSS 多高都是 LOW。
   - 每条公告的结论：立即修复 / 尽快修复 / 接受并备注，附一行理由。
4. 为每个"立即修复"找到能关闭它的最小升级（公告元数据中的 fixed-in 版本）；
   若只有大版本升级才能关闭，注明这一点及迁移代价。
5. 交付：一张审计表（公告 · 包 · 是否直接依赖 · 是否可达 · 结论 · 最小修复），
   按真实优先级排序——然后交给 `safe-upgrade-pr` 执行实际升级。
   提供一个 CI 防护（例如一个 osv-scanner 步骤），让新公告在 PR 上暴露，而不是等到下次审计。