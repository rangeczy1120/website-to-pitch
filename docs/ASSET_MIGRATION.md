# 原始工程迁移清单

**当前仓库保存工作流文档，未获得以下实际文件。** 文件名、路径、实现职责来自原交接报告，而不是本次对文件的直接检查。请在原 Antigravity 工作区导出并审查后再增量上传；不要仅凭文件名创建空壳冒充已经迁移的实现。原始完整路径见私有 [PROJECT_HANDOFF.md](../archive/PROJECT_HANDOFF.md)。

## 高优先级：保全实战资产，先不重构

| 优先 | 原文件/目录 | 目的 | 迁移要求 |
| --- | --- | --- | --- |
| P0 | presentation/research/{PRODUCT_ANALYSIS,DESIGN_SYSTEM,STORYLINE}.md | 保全证据、品牌基线、叙事规划 | 保留原始记录，脱敏后可作为示例 |
| P0 | presentation/previews/（三套方案、comparison.html、DESIGN_OPTIONS.md） | 保全视觉选择过程 | 分离 MOOWORK 专属素材 |
| P0 | presentation/final/ 的 index.html、styles/deck.css、scripts/deck.js | 固定 16:9 模块化 V1 底稿 | 审计其中图标、第三方素材和路径 |
| P0 | presentation/moowork-keynote/ 的 index.html、styles/keynote.css、scripts/keynote.js | 全屏 keynote 模块化 V2 底稿 | 保留历史版本；剥离品牌内容时用新目录 |
| P0 | Antigravity scratch/qa-final.mjs、qa-moowork.mjs、test-isolated-html.mjs | 真实 CDP QA 实现 | 先保留 Windows 基线，再抽出可配置工具 |
| P0 | scratch/pack-standalone.ps1 | 已验证离线打包实现 | 保留 Windows 原版作为回归基准 |
| P1 | scratch/capture-local-hd.mjs、capture-hd-home.mjs、capture-hd-live.mjs、render-hd-hero.html | 2×高清捕获与静态渲染 | 只处理合法可访问的本地/公开页面 |
| P1 | scratch/make-overview.mjs、final-overview-sheet.html | 截图总览 | 迁出硬编码目录 |
| P1 | presentation/reports/QA_REPORT.md、screenshots/、最终 v2.2 HTML、V1 PDF | 保存实际验收证据和输出参考 | 需要确认产品/团队授权、截图隐私；私有归档亦先脱敏 |
| P1 | 真实历史聊天提示词（若能导出） | 保留迭代过程与人工选择 | 去除个人信息、内部账户/API key/Cookie 及无关对话 |

## 下一步如何收集

回到 Antigravity 原工作区，请它复制上述实际文件到一个新建的、与产品工程隔离的导出目录，生成 manifest（相对路径、字节数、SHA-256、用途、依赖、敏感性/授权、是否可公开、是否实际可运行）。不要修改原产品业务代码，不要上传账号凭据、私钥、浏览器会话、完整用户数据、个人目录信息或未授权素材。若代码引用真实产品数据，先以合成样例替换并重新验收。上传 ZIP 或授权 Agent 访问完整导出目录，核对哈希后再向本仓库迁移。公开发布前，需要删除或另存私有交接文档（含本地路径）且清理 Git 历史中的敏感内容；仅删除工作树文件并不会使历史消失。

## 建议的最终迁移位置（尚未生成）

```text
templates/fixed-16x9/
templates/spatial-keynote/
templates/components/
scripts/lib/cdp.mjs
scripts/lib/find-browser.mjs
scripts/capture-site.mjs
scripts/qa-deck.mjs
scripts/make-contact-sheet.mjs
scripts/bundle-standalone.mjs
scripts/verify-isolated.mjs
scripts/export-pdf.mjs
tests/
```

先迁移实际文件并重跑 MOOWORK 基线，再把品牌专属内容重构成真正可替换的参数、组件与模板。没有原始源文件前，不建议从报告重写后自称是原版本。
