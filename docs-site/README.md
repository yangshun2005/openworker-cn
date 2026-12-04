# OpenWorker 文档站点

`docs/harness/` 中的纯 Markdown 是权威内容，可在 GitHub 上直接阅读。
`pages.json` 决定公开导航；`scripts/prepare.mjs` 添加站点专用的
frontmatter 并重写链接。只发布面向用户的指南。切勿编辑生成的 `src/content/docs/`。

```sh
npm ci
npm run dev -- --host 127.0.0.1 --port 4321
# http://127.0.0.1:4321/docs/sdk/
npm run build
npm run preview -- --host 127.0.0.1 --port 4321
```

`dist/` 是静态 HTML/CSS/JavaScript，可直接部署到 `/docs/sdk/` 下的静态主机。
搜索索引在生产构建时生成。本地预览与部署的页面内容完全一致；发布是单独的操作。

原有 Markdown 准备流水线保留。Studio 现在使用共享的自定义 Astro 布局，不再使用 Starlight 展示组件。Pagefind
在静态构建后索引 `pages.json` 中的公开指南；预览页和错误页
被排除。站点构建不需要私有仓库。

## 桌面应用预览

桌面用户指南位于 `docs/desktop/guides/`。`desktop-pages.json` 是它们
显式的发布清单。它们复用 Studio，但拥有自己的导航、
内容目录、输出和搜索索引；常规构建仍为 SDK。

```sh
npm run desktop:build
npm run desktop:preview -- --host 127.0.0.1 --port 4330
# http://127.0.0.1:4330/docs/desktop/
python3 scripts/verify-built.py dist-desktop /docs/desktop desktop
```

上述 Desktop 脚本使用 POSIX 环境变量赋值语法。在其他 shell 中，
先设置 `OW_DOCS_PRODUCT=desktop`，再运行 `npm run prepare-content`、`npx astro build`
和 `npx pagefind --site dist-desktop --root-selector "[data-pagefind-body]"`。
运行 `npm run preview` 时也需保持该变量。按顺序构建产物；
生成的公共资源目录会针对所选产品刷新。

初始 Desktop 页面是本地、noindex 的预览。SDK 设计对比
路由和源码包不包含在 Desktop 构建中。发布是单独步骤：现有托管准备和路由指向 `/docs/sdk/`，
未经审核的托管变更不得用于部署 Desktop 输出。

## 纯 Markdown 中的语言标签页

用 HTML 注释标记和普通标题包裹备选内容：

~~~~markdown
<!-- sdk-tabs -->

### TypeScript

```typescript
const session = await agent.newSession();
```

### Rust

```rust
let session = agent.new_session().await?;
```

<!-- /sdk-tabs -->
~~~~

GitHub 会显示两个带标签的示例。站点将它们转为可访问的标签页，
整页共享 TypeScript/Rust 选择，并支持键盘导航
（方向键、Home 和 End）。无 JavaScript 时两个示例仍可阅读。
起始命令的备选内容使用 `TypeScript / Electron` 和 `Rust / Tauri`。
构建会拒绝缺失结束标记、重复语言和不支持的标签。
围栏示例内容会保留，包括 `example=desktop` 测试标记。

## 示例源码抽屉

`<!-- sdk-source: desktop -->` 或 `<!-- sdk-source: web -->` 为 Markdown 指南添加源码按钮。
点击或键盘激活时打开可访问对话框，
支持文件导航、复制和 Escape 关闭。悬停不会打开。

构建从 `harness/examples/quickstart/` 读取 `scripts/source-examples.mjs` 中的显式允许列表，
并生成静态 JSON。示例源码没有第二份副本需要维护，
也不进行目录扫描或运行时文件访问。
新增源码文件必须显式加入清单。生成的 JSON 和
内容被 Git 忽略。完整示例的链接在 GitHub 上
及禁用 JavaScript 时仍可用。

技能安装命令使用 `<!-- sdk-install-tabs -->`，包含 `### Codex` 和
`### Claude Code` 小节，可选后跟 `### OpenWorker`，以
`<!-- /sdk-install-tabs -->` 闭合。它们渲染为
紧凑、中性的命令面板。在 shell 围栏上设置 `frame="none"` 可
省略装饰性终端标题栏。编码代理选择独立于
TypeScript/Rust 选择；两种备选内容在 GitHub 上均保持可读。

## Studio 布局

`src/layouts/StudioDocs.astro` 是所有公开指南的共享布局。它包含
有界文章栏、可展开当前小节的紧凑侧边栏、
浅色语法高亮代码、柔和灰色折叠块和全文搜索。
`docs/harness/` 中的 Markdown 仍是权威内容。渲染器将
第一句正文提升为页面简介，其余内容原样保留；
表格开头的指南在文章中保留完整内容。

- `src/lib/render-guide.mjs`：通用 Markdown 渲染和标题。
- `src/lib/navigation.mjs`：分组导航和下一页顺序。
- `src/styles/studio.css`：共享视觉令牌和布局。
- `src/scripts/guide.ts`：复制和小节跟踪。
- `src/scripts/docs-search.ts`：Pagefind 搜索对话框和紧凑屏导航。
- `scripts/verify-built.py`：全指南路由、内部链接和内容检查。

`npm run build` 生成索引后，生产预览中即可使用搜索。
运行 `python3 scripts/verify-built.py dist /docs/sdk` 验证构建路由。
版本化部署使用 `OW_DOCS_BASE`；所有资源、链接和搜索 URL
都遵循该 base。部署不需要 Node 服务器。

## 保留的设计预览

原有对比路由仍在导航和搜索/站点地图之外：
`/docs/sdk/previews/desktop/apple/` 和 `/docs/sdk/previews/desktop/notion/`。
Studio 已被选中并应用于所有 SDK 指南；Editorial 保留为参考。
预览共享相同内容、标签页和源码浏览器。

## 只读源码工作区

源码抽屉使用可折叠、键盘可导航的文件夹树和
CodeMirror 6 查看器。编辑器仅在抽屉打开时动态导入；
语言支持按需加载。它提供语法高亮、
行号、折叠、文件内查找、可选文本和自动换行开关。
复制使用清单中的精确内容，而非渲染/虚拟化后的 DOM。

`src/lib/source-tree.mjs` 负责层级/过滤/语言选择；
`src/scripts/source-editor.ts` 负责只读编辑器配置；
`src/scripts/source-explorer.ts` 负责交互/生命周期。对话框关闭时
编辑器视图被销毁。查看器分块加载失败时保留纯文本回退。
源码允许列表仍是权威；不添加仓库扫描
或服务端文件访问。CodeMirror 是文档依赖，不是 Rust
SDK 或运行时依赖。