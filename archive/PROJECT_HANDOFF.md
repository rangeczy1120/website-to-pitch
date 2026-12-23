# Website-to-Pitch Deck 工作流技术审计与项目交接文档 (`PROJECT_HANDOFF.md`)

> **文档性质**：基于 MOOWORK 哞工（原 Career Radar 双轨仓库）实战验证形成的完整技术审计、资产清点与开源重构交接文档。  
> **审计时间**：2026-12-23  
> **审计范围**：`d:\UserData\Desktop\职业雷达\小组展示\presentation\` 全部产物及会话期临时脚本（`scratch/`），未对原产品业务代码及当前演示代码作任何修改。  
> **事实约束**：本文档中所有路径、仓库 URL、Commit SHA、许可证、脚本行数与测试指标均来自本次会话实测证据，不虚构未运行或未实现的能力。

---

## 一、实际执行流程（End-to-End Execution Flow）

本次验证并非单次线性生成，而是真实经历了 **V1 正式双轨 14 页路演版（`presentation/final/`）** 到 **V2 纯 MOOWORK 5 分钟全屏交互式 Keynote（`presentation/moowork-keynote/` + 独立单文件 HTML）** 两代完整闭环。完整流程拆解为 **8 个阶段**：

```mermaid
flowchart LR
  S0["S0 环境与Skill审计"] --> S1["S1 产品逆向与视觉提取"]
  S1 --> S2["S2 三套视觉方案探索"]
  S2 -->|"人工确认方向"| S3["S3 V1 14页固定16:9路演版 + QA/PDF"]
  S3 -->|"人工纠偏: 聚焦MOOWORK/去噪/5min大纲"| S4["S4 V2大纲重构与空间舞台引擎"]
  S4 --> S5["S5 高清素材替换与2x渲染"]
  S5 -->|"人工提供5张登录态截图+思路大纲"| S6["S6 14幕交互精修与视觉打磨"]
  S6 --> S7["S7 双分辨率浏览器QA + 单文件打包 + 隔离验证"]
```

### 1.1 逐阶段执行顺序、输入、输出与人机分工

| 阶段 | 执行顺序与核心动作 | 输入 | 输出 | 执行方式（人机边界） |
| :--- | :--- | :--- | :--- | :--- |
| **S0 · 环境与 Skill 准备** | 检查 Git 状态、Node (`v24.16.0`)、Playwright Chromium 缓存与本机已装 Skill；查阅 `zarazhangrui/frontend-slides` 在线规范与 MIT 许可；确认不重复安装重叠 Skill、不污染原仓库依赖 | 初始需求 Prompt、本机环境目录 | 环境基线结论（零 `npm install`、直连本地 Chromium CDP） | **Agent 自动完成** |
| **S1 · 产品逆向工程与视觉提取** | 读取原仓库核心业务代码与 MOOWORK 设计规范（`README.md`、`AGENTS.md`、`ARCHITECTURE.md`、`index.html`、`style.css`、`app.js`、`*-ui.js`、`worker.mjs`、`moowork-kit/*`、`design-lab/site-mvp/*`）；派生只读 `browser` 子 Agent 勘查线上产品页 | 本地仓库 `d:\UserData\Desktop\职业雷达`（Commit `75fb6616`）、线上体验地址 | `research/PRODUCT_ANALYSIS.md`、`research/DESIGN_SYSTEM.md`、`research/STORYLINE.md` | **Agent 自动完成**（中间因用户补充真实线上地址 `https://career-radar-workbench.netlify.app/app/` 做二次对齐） |
| **S2 · 三套视觉方案探索** | 基于提取的真实 Token 与素材，构建 3 套可运行 HTML 方案（A: Editorial Professional / B: Botanical Scientific / C: Modern Product Showcase，每套 4 页）；无头浏览器 1920×1080 逐页截图并拼图对比 | `DESIGN_SYSTEM.md`、`STORYLINE.md`、原站原生素材 | `previews/option-a|b|c/`、`previews/comparison.html`、`previews/DESIGN_OPTIONS.md`、`screenshots/previews/` | **Agent 生成与截图** → **人工评审确认**（选定 B×C 融合，并确认以 Netlify MOOWORK 为准） |
| **S3 · V1 正式 14 页路演版构建与质检** | 编写零外部依赖固定 16:9 幻灯片舞台（`deck.css` / `deck.js`），逐页排布 14 页正式路演内容；运行 `qa-final.mjs` 执行 8 维浏览器质检；人工复核截图修复 4 项排版/裁切问题并导出矢量 PDF | 确认后的视觉方案、全部研究文档与原站截图 | `final/index.html`、`final/styles/deck.css`、`final/scripts/deck.js`、`final/Career-Radar-Pitch-Deck.pdf`、`reports/QA_REPORT.md`、`screenshots/final/` | **Agent 自动开发与多轮 QA** → **人工审阅** |
| **S4 · V2 品牌收口与全屏交互引擎重构** | 按用户 4 点核心意见推翻传统固定框翻页：删除 Career Radar 双品牌与开发文件名噪音、先出 5 分钟极简大纲、新建独立 `moowork-keynote/` 保留 V1 备份、重构为 `100vw × 100svh` 流式空间舞台与创意交互 | 用户评审反馈 + 附图、确认后的 5 分钟大纲 | `moowork-keynote/index.html`、`styles/keynote.css`、`scripts/keynote.js`（首版交互原型） | **人工决策定调（品牌/大纲/新建目录）** → **Agent 全量重构** |
| **S5 · 高清素材与真实界面采集** | 尝试采集线上高清图时遇到 Netlify 访问验证页（严守安全红线未绕过）；通过本地 `design-lab/site-mvp/` 脱壳静态渲染 `2880×1800` 2× Retina 首页/登录图；接收用户提供的 5 张 `2000px` 真实登录态 `moowork1` 工作台截图并按原生比例精准适配 | 本地静态站点源码 + **用户上传的 5 张 2000px 实拍图** | `moowork-keynote/assets/`（18 份纯 MOOWORK 素材，0 Career Radar 图片） | **人机协同**（登录态真机截图由**人工提供**，本地 2× 渲染与比例裁切由 **Agent 完成**） |
| **S6 · 叙事重构与高频视觉精修** | 导入用户上传的 `MOOWORK-5分钟路演大纲-用户思路版.md` 重排为 14 幕用户动线（开场→目录→现实背景→过渡→首页+5 空间→过渡→反馈→对比表→结尾）；多轮响应用户微调（浅色高级过渡页、迷你小牛光标、12 枚碎片收拢锻造大徽章、移除右上角时间胶囊、第 13 页改 4×3 交互式对比矩阵） | 用户思路大纲 `.md` + 多轮截图批注反馈 | 持续演进的 `moowork-keynote/*`（最终 14 幕版本） | **人工逐幕审美把关与提需求** → **Agent 精准修改与截图回证** |
| **S7 · 自动化双屏质检 + 离线单文件封装 + 隔离验收** | 运行 `qa-moowork.mjs` 校验 14 幕渲染、禁词清零、`1920×1080` 与 `1440×900` 溢出与碎片裁切；运行 `pack-standalone.ps1` 去重内联 CSS/JS/全部图片为单文件 HTML；运行 `test-isolated-html.mjs` 在全新空目录验证 0 外链、17/17 图片完整与 Lightbox 正常 | `moowork-keynote/*` | `MOOWORK-哞工-5分钟路演展示.html`（用户归档为 `v2.html` / `v2.1.html` / `v2.2.html`，最终版 `3.85 MiB`）、`moowork-keynote/screenshots/*.png` | **Agent 全自动执行** |

---

## 二、第三方 Skill 与开源依赖审计

本节严格区分「实际调用/复用」「仅作规范参考」「仅测试期工具」「完全未使用」，避免任何虚假声明。

### 2.1 GitHub / 本地 Agent Skills 审计

| Skill 名称 | 来源 URL / 本地路径 | 版本 / Commit | 实际调用了哪些文件 | 许可证与版权声明 | 使用性质 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`frontend-slides`** | `https://github.com/zarazhangrui/frontend-slides` | 未 `git clone` 本地安装，无本地 pinned commit SHA（通过 `search_web` 检索其在线文档） | 仅在线检索阅读 `SKILL.md` 与 `STYLE_PRESETS` 规范摘要；未下载或执行任何代码文件 | **MIT License**，Copyright (c) Zara Zhang（由在线检索及 `html-slides/CREDITS.md` 交叉印证） | **仅作为设计方法论参考**（零依赖单文件、Anti-AI-Slop、三套视觉预设探索门禁、内容密度上限） |
| **`html-slides`**（连带同级 `html-canvas`） | 本机预装：`C:\Users\1\.agents\skills\html-slides\`（非 Git 仓库，无上游 remote URL / commit） | `version: 2.5.0`，`last_updated: 2026-11-12`（取自 `SKILL.md` frontmatter） | **仅读取** `SKILL.md`（183 行）与 `CREDITS.md`（30 行）；**未调用** `scripts/new-deck.py`、`assets/slide-engine.js`、`presets/*.yaml` 或 `assets/fonts/*.woff2` | 目录内无根 `LICENSE` 文件；其 `CREDITS.md` 声明借鉴 `zarazhangrui/frontend-slides` (MIT)，内嵌字体源 `@fontsource` (SIL OFL 1.1)。因本次未复制其任何代码或字体，最终产物不含其版权文件 | **仅作为本地能力盘点与规范参考**（避免重复安装重叠 Skill） |
| **`slideshow`**（HyperFrames） | 本机预装：`C:\Users\1\.gemini\config\skills\slideshow\SKILL.md` | 无版本号（HyperFrames 插件配套 Skill） | 仅在 S0 读取 `SKILL.md` 评估适用性；因依赖 `hyperframes present` 服务不满足双击离线 HTML 诉求，**直接放弃** | HyperFrames 插件生态自带 | **评估后未采用** |

### 2.2 运行时依赖、测试工具与原仓库资产审计

| 依赖 / 资产 | 来源 / 本地路径 | 版本 / Commit | 用途 | 许可证与版权 | 是否进入最终交付 HTML |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Lucide Icons（内联 SVG path）** | `https://lucide.dev`（同原仓库 `design-lab/site-mvp/shared/LUCIDE_LICENSE.txt`） | 仅复用原站少量线性图标 path | V1 (`final/index.html`) 少量导航/状态图标；V2 (`moowork-keynote/`) 基本未再引用 | **ISC License**（部分源自 Feather MIT，Copyright Cole Bemis 2013–2022 & Lucide Contributors 2022） | 仅 V1 内联少量 `<path>`；V2 极少/无 |
| **Node.js（内置 WebSocket）** | 本机环境 `node -v` | `v24.16.0` | 执行全部 `.mjs` CDP 自动化质检与高清截图脚本（免安装 `playwright`/`puppeteer` npm 包） | MIT License | 否（仅开发/质检期） |
| **Playwright Chromium Headless Shell** | `C:\Users\1\AppData\Local\ms-playwright\chromium_headless_shell-1223\chrome-headless-shell-win64\chrome-headless-shell.exe` | `Google Chrome for Testing 148.0.7778.96` | 无头渲染截图、DOM 溢出审计、禁词检查、PDF 打印导出、隔离目录单文件验真 | Chromium BSD-style License | 否（仅开发/质检期） |
| **Windows PowerShell 5.1 + .NET `System.Drawing`** | Windows 系统内置 | PowerShell 5.1 | `pack-standalone.ps1` 资源去重、>1MB PNG 转 HQ JPEG (`q=92`)、单文件 HTML 封装 | Microsoft Windows 内置组件 | 否（仅打包期） |
| **MOOWORK / Career Radar 原仓库资产** | `https://github.com/rangeczy1120/career-radar`（本地 `d:\UserData\Desktop\职业雷达`） | 本地审计 Commit：`75fb6616c907f6b00e1c7ee6789e2ab5c953cb67`（`2026-12-15`） | 复用原站品牌徽标 `default-avatar.svg`、纹理 `grain.png` / `leaf-shadow.png`、配图 `photo-*.jpg/webp`、本地静态页源码 | 原产品仓库自有资产（开源独立项目时需替换为可公开授权的示例网站素材） | **是**（直接复用并 Base64 内嵌于 MOOWORK 演示包） |
| **用户上传的 5 张 2000px 登录态截图** | 会话附件 `.user_uploaded/media_179794905*.jpg` 等 5 份 | `2026-12-22` 实拍 | 替换 V2 五大工作台（经历库/岗位探索/AI 简历/简历管理/申请记录）界面截图 | 用户提供之产品实拍素材 | **是**（保存为 `moowork-keynote/assets/ui-*.jpg` 并内嵌） |

> **零外部运行时依赖声明**：经代码审计与 `test-isolated-html.mjs` 实测，本次交付的 V1 (`final/index.html`) 与 V2 (`moowork-keynote/index.html`、`MOOWORK-哞工-5分钟路演展示v2.2.html`) **均未使用** Reveal.js、GSAP、Tailwind CDN、Google Fonts CDN 或任何第三方 JS/CSS 框架（`externalStyleOrScriptTags === 0`）。

---

## 三、原创开发部分（Original Work & Reusable Engineering）

### 3.1 原创文件清单（路径、规模与职责）

#### A. 产品研究、设计基线与质量报告（工作区 `presentation/`）
- [PRODUCT_ANALYSIS.md](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/research/PRODUCT_ANALYSIS.md)（24,317 B）：原产品双轨定位、功能完成度矩阵（已实现/部分实现/规划中）、技术架构与代码证据索引。
- [DESIGN_SYSTEM.md](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/research/DESIGN_SYSTEM.md)（11,370 B）：从原站 CSS 变量与 `design-tokens.json` 提取的真实色板、字体栈、圆角、阴影、质感层与禁用规范。
- [STORYLINE.md](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/research/STORYLINE.md)（18,340 B）：14 页逐页标题、核心论点、代码依据、视觉形式与演讲目的设计。
- [previews/DESIGN_OPTIONS.md](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/previews/DESIGN_OPTIONS.md)（8,023 B）+ `previews/option-a|b|c/` + [comparison.html](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/previews/comparison.html)（4,759 B）：三套差异化可运行视觉原型与横向优劣对比页。
- [QA_REPORT.md](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/reports/QA_REPORT.md)（8,522 B）：V1 14 页 8 维浏览器质检报告与首轮 4 项问题闭环修复记录。

#### B. V1 传统 16:9 像素锁定路演引擎（`presentation/final/`）
- [final/index.html](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/final/index.html)（1,293 行 / 88,934 B）：14 页正式路演结构 + 内联架构 SVG 图 + 演讲者备注。
- [final/styles/deck.css](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/final/styles/deck.css)（941 行 / 35,752 B）：`1920×1080` 固定舞台缩放、标本馆直角标尺、分步揭示动效与 `@media print` 精确分页。
- [final/scripts/deck.js](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/final/scripts/deck.js)（311 行 / 12,696 B）：键盘翻页、`.fragment[data-step]` 分步控制、14 页缩略图总览、双屏 `BroadcastChannel` 演讲者控制台、`window.DeckAPI` 自动化测试钩子。

#### C. V2 全屏交互式 Keynote 引擎（`presentation/moowork-keynote/`）
- [moowork-keynote/index.html](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/moowork-keynote/index.html)（804 行 / 51,816 B）：14 幕纯 MOOWORK 用户动线演示结构 + 全屏 Lightbox + 5 分钟浮动控制胶囊 + `N` 讲稿抽屉。
- [moowork-keynote/styles/keynote.css](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/moowork-keynote/styles/keynote.css)（1,085 行 / 48,044 B）：
  - `100vw × 100svh` 空间舞台、`clip-path` Iris Wipe 明暗虹膜转场、3D 景深切幕；
  - Scene 03 基于 CSS Container Queries (`container-type: size` + `cqw`/`cqh`) 的 12 枚碎片径向聚拢与双轨道发光徽章锻造动画；
  - Scene 06 无遮挡 1.55× 放大镜透镜、Scene 08 A4 Word 产出品与 Evidence X-Ray 透视、Scene 12 拖拽式 `clip-path` Before/After 对比滑块、Scene 13 四列交互式对比矩阵、极简瑞士风目录与浅色过渡页。
- [moowork-keynote/scripts/keynote.js](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/moowork-keynote/scripts/keynote.js)（432 行 / 21,717 B）：滚轮动量切幕、触控滑动、Iris Wipe 鼠标点击坐标源起动画、Canvas 漂浮粒子场、迷你小牛跟随光标（`[data-no-cursor]` 自动隐藏）、5 分钟可暂停/归零计时器、全量交互状态控制器与 `window.KeynoteAPI`。

#### D. 原创自动化采集、视觉质检与单文件打包脚本（全部位于 `C:\Users\1\.gemini\antigravity\brain\662c9569-d9be-48c0-a9ee-6c6d0492f89f\scratch\`）

| 脚本名称 | 规模 | 核心实现职责 |
| :--- | :---: | :--- |
| `qa-final.mjs` | 224 行 / 9,185 B | 原生 Node `WebSocket` 直连 Chromium CDP：完成 V1 14 页 1920×1080 截屏、DOM `scrollHeight` 溢出检测、破图检查、1366×768 缩放验算、分步动画步进测试、中文字体栈校验与 PDF 导出 |
| `qa-moowork.mjs` | 160 行 / 7,807 B | 针对 V2 14 幕全屏版：新增**禁词/开发噪音合规扫描**（自动拦截 `Career Radar`/`ROADMAP.md`/`AGENTS.md`/`SOURCE:` 等 13 个禁词）、交互状态自动触发截图（Scene 03 碎片收拢态、Scene 08 Word 产出品态）以及 **`1920×1080` & `1440×900` 双分辨率碎片边界防裁切校验** |
| `pack-standalone.ps1` | 113 行 / 5,555 B | 离线单文件打包器：内联 CSS/JS 与 CSS `url("../assets/...")`、提取全站引用素材去重生成 `window.__MOOWORK_ASSETS__` Base64 注册表、对 >1MB 不透明 PNG 自动重采样为 `2400×1500` JPEG (`q=92`)，生成零外链单文件 HTML（`3.85 MiB`） |
| `test-isolated-html.mjs` | 110 行 / 4,682 B | 跨机可移植性回归测试：将单文件 HTML 复制到全新清空目录 `scratch/isolated-check/` 下运行，断言 `externalImgRefs === []`、`externalStyleOrScriptTags === 0`、`brokenImgs === []`、`horizontalOverflow === false` 且点击触发 Lightbox 正常加载 Data URI |
| `capture-local-hd.mjs` / `capture-hd-home.mjs` / `capture-hd-live.mjs` / `render-hd-hero.html` | 99–112 行 / 63 行 | 2× Retina (`deviceScaleFactor=2`) 本地页面截图实验与脱壳静态包装页（绕过 `fluid.js` WebGL 持续重绘阻塞 CDP 截图问题） |
| `make-overview.mjs` + `final-overview-sheet.html` | 123 行 | 自动拼合 14 张 1920×1080 截图为缩略图总览拼版 `overview-14-slides.png` |

### 3.2 五大核心能力的技术实现方式

1. **网站视觉提取（Site Visual Extraction）**：代码优先（直接解析原站 `style.css`、`tokens.css`、`design-tokens.json`、真实图片/SVG 目录）+ 线上只读视觉核验（通过浏览器观察真实渲染层次、字体搭配与留白比例），拒绝凭空编造新品牌。
2. **Design System 固化**：以 Markdown + 明确 Hex/字体/圆角/阴影/禁区契约沉淀为 `DESIGN_SYSTEM.md`，并映射为演示 CSS 根变量（`:root`），确保幻灯片呈现为原站品牌延伸。
3. **路演架构策划**：先做事实边界盘点（区分已实现/部分实现/规划中/合成演示数据，禁止编造商业指标），再基于目标时长（如 5 分钟 = 14 幕含目录与 2 个呼吸过渡页）形成结构化大纲，经人工定稿后再编码。
4. **HTML 生成与单文件封装**：以「模块化源码目录开发（`index.html` + `styles/` + `scripts/` + `assets/`）→ 自动化脚本去重内联打包为单文件 HTML」的**双形态交付架构**，兼顾可维护性与“发一个文件就能在任意电脑离线打开”的传播性。
5. **浏览器视觉质检（Visual QA Gate）**：以 Node 原生 `WebSocket` 直连 Headless Chromium CDP，组合 **程序化断言**（溢出、破图、禁词、双分辨率边界、隔离目录零外链）与 **视觉逐张审图**（Agent 通过 `read_file` 实际查看每张 PNG 截图，发现孤字折行、边缘裁切、图标遮挡后立即改代码再重跑验收）。

### 3.3 可独立抽象为自有 Skill 的能力模块

| 抽象能力模块 | 建议独立 Skill / 子模块名 | 核心输入 → 输出 | 跨网站复用价值 |
| :--- | :--- | :--- | :---: |
| **1. 产品与视觉逆向提取** | `site-to-design-system` | 仓库路径 / 公开 URL → `PRODUCT_ANALYSIS.md` + `DESIGN_SYSTEM.md` + 资产清单 | 极高 |
| **2. 路演叙事与时间编排** | `pitch-storyliner` | `PRODUCT_ANALYSIS.md` + 演讲时长/受众 → 带时间配比与真实边界标注的 `STORYLINE.md` | 极高 |
| **3. 三方案视觉探索门禁** | `deck-style-explorer` | `DESIGN_SYSTEM.md` → 3 套 4 页可运行对比原型 + 1920×1080 拼图对比 | 高 |
| **4. 全屏交互式 HTML 舞台引擎** | `interactive-keynote-engine` | 确认大纲 + 品牌 Token + 真实产品图 → 零依赖响应式 100vw×100svh 交互式 HTML 演示（含转场/放大镜/对比矩阵/计时器/讲稿） | 极高 |
| **5. 零依赖 CDP 视觉质检与单文件打包器** | `deck-qa-and-bundler` | 源码目录 → 多分辨率截图 + 合规/溢出/裁切报告 + 独立离线单文件 HTML + 隔离目录验收 | 极高 |

---

## 四、MOOWORK 验证结果审计

### 4.1 最终生成文件全量清点

#### 核心当前交付物（V2 · 纯 MOOWORK 5 分钟路演版）
- **独立单文件离线版（最终最新封装）**：
  - [MOOWORK-哞工-5分钟路演展示v2.2.html](file:///d:/UserData/Desktop/职业雷达/小组展示/presentation/MOOWORK-哞工-5分钟路演展示v2.2.html)（`4,035,877 bytes` / `3.85 MiB`，含 13 份去重内嵌资产，包含全部最新改动：12 枚碎片锻造徽章 + 移除右上角时间胶囊 + 第 13 页 4×3 交互对比矩阵）
  - 历史归档版本（用户手动重命名留存）：`MOOWORK-哞工-5分钟路演展示v2.html`（3.52 MiB）、`MOOWORK-哞工-5分钟路演展示v2.1.html`（3.85 MiB）
- **可编辑模块化源码**：
  - `d:\UserData\Desktop\职业雷达\小组展示\presentation\moowork-keynote\`：`index.html`、`styles/keynote.css`、`scripts/keynote.js`、`assets/`（18 份纯 MOOWORK 素材）、`screenshots/`（26 张全场景及交互态实机截图）

#### 归档研究与 V1 备份产物
- **研究与规划文档**：`presentation/research/`（`PRODUCT_ANALYSIS.md`、`DESIGN_SYSTEM.md`、`STORYLINE.md`、`DESIGN_OPTIONS.md`）
- **三套视觉对比原型**：`presentation/previews/`（`option-a/`、`option-b/`、`option-c/`、`comparison.html`、`DESIGN_OPTIONS.md`、`shared-assets/`）+ `presentation/screenshots/previews/`
- **V1 14 页正式双轨路演版（完整备份）**：`presentation/final/`（`index.html`、`styles/deck.css`、`scripts/deck.js`、`vendor/README.md`、`assets/`、`Career-Radar-Pitch-Deck.pdf` 8.21 MiB）+ `presentation/screenshots/final/` + `presentation/reports/QA_REPORT.md`

### 4.2 实测验证效果（量化证据）

- **V2 最新自动审计结果（2026-12-22 23:12 `qa-moowork.mjs` + `test-isolated-html.mjs`）**：
  - `totalScenes: 14`，`forbiddenHits: []`（0 品牌混淆词、0 开发文件名泄露）
  - `totalImgs: 17`，`brokenImgs: []`（源码版与隔离单文件版均 100% 加载）
  - `externalImgRefs: []`，`externalStyleOrScriptTags: 0`（完全离线可运行）
  - `horizontalOverflow: false`（`1920×1080` 与 `1440×900` 均无水平溢出）
  - `SHARD CHECK 1920x1080`: `12/12` 碎片 `clipped: []`；`SHARD CHECK 1440x900`: `12/12` 碎片 `clipped: []`
  - `LIGHTBOX CHECK`: `{"loginLightboxOk": true, "closedOk": true}`
  - 第 13 页 4×3 对比矩阵 16 格内容全部单行整齐排布，零孤字折行；第 12 页诚实保留 `[内测反馈待补]` 占位与 `场景耗时估算` 披露。
- **原产品仓库零污染验证**：`d:\UserData\Desktop\职业雷达` 业务源码、图片、Worker 与线上配置全程未修改、未提交、未推送。

### 4.3 遇到的工程问题与已落地的解决方案

| # | 遇到的真实问题 | 根因分析 | 已落地的解决方案 |
| :---: | :--- | :--- | :--- |
| 1 | 无头浏览器打开线上 Netlify `/app/` 被拦截在「访问验证」门禁页 | 线上站点启用了访问验证保护 | 严格遵守安全边界不绕过；对静态公开首页/登录页改用本地源码 2× 渲染，对登录后的 5 大工作台画面由用户提供真实 `2000px` 截图 |
| 2 | 抓取本地首页 2× 截图时 CDP `Page.captureScreenshot` 无限挂起超时 | 原站 `fluid.js` WebGL 流体动画持续占用主线程帧渲染循环 | 编写脱壳静态包装页 `render-hd-hero.html`（屏蔽 WebGL 循环保留全部真实视觉 DOM）并配合 Chromium CLI 截出 `2880×1800` 无损 Retina PNG |
| 3 | 早期滚动式切幕使用 `scrollIntoView` 与 CSS `scroll-behavior: smooth` 冲突导致切页停在半屏 | 原生平滑滚动与滚轮事件互相打架 | 重构为 `position: fixed; inset: 0;` 空间舞台 + 滚轮累积阈值动量锁 + Iris Wipe / 3D Depth 状态切换 |
| 4 | V1 固定 `1920×1080` + `transform: scale()` 在非 16:9 屏幕四周出现留白/黑边 | 固定画布比例无法自适应宽屏/Mac 16:10 视口 | V2 升级为 `100vw × 100svh` 流式满屏布局 + `clamp()` 弹性字号与间距体系 |
| 5 | 5 张 2000px 实拍图放入 16:10 画框时出现左右微裁切或底部第三方角标露边 | 实拍图原生宽高比各异（如 `2000×1228`、`2000×1153`） | 针对 `#jobs-stage` 与 `#versions-frame` 按实拍原生 `aspect-ratio` 精确锁框，对 `#apps-frame` 用 `object-position` 干净裁去底部角标 |
| 6 | 58px 圆形文字光标在经历库页遮挡 1.55× 放大镜视野 | 定制光标尺寸过大且未与交互透镜互斥 | 统一缩小为 22–26px 低透明 MOOWORK 小牛图标，并在 `[data-no-cursor]` 区域自动隐藏 |
| 7 | Scene 03 的 12 枚碎片在 `1440×900` 笔记本上 4 枚触边裁切；Scene 13 对比表出现多处 1 字孤行 | 碎片使用固定 `px` 偏移未随容器缩放；表格列宽与字号临界于 22 汉字 | 碎片容器启用 CSS Container Queries (`container-type: size`) 改用 `cqw`/`cqh` 百分比定位；精调表格列宽 `0.80fr / 1.40fr / 1.40fr / 1.58fr` 与 `clamp(13px, 0.94vw, 14.2px)` |

### 4.4 尚未解决的技术问题（开源前必须补齐）

1. **单文件打包器强绑定 Windows**：`pack-standalone.ps1` 依赖 PowerShell 5.1 与 `.NET System.Drawing`，在 macOS / Linux 无法运行；需重写为跨平台 Node.js 脚本（如使用 `sharp` 或可降级纯 Node Base64 打包）。
2. **质检脚本路径硬编码**：`qa-moowork.mjs`、`qa-final.mjs`、`test-isolated-html.mjs` 均硬编码了本机 Chromium 路径、工作区绝对路径与 MOOWORK 专属禁词表，尚未抽离为 CLI 参数 + 配置文件（`pitch.config.json`）。
3. **V2 尚未做自动化 PDF 导出闭环验证**：虽然 `keynote.css` 保留了 `@media print` 规则，但尚未运行自动化 PDF 导出并逐页检查 V2 交互组件（放大镜、对比滑块、A4 切换态）在静态打印下的呈现完整性。
4. **未内嵌中文字体子集**：为控制零外链单文件体积（`3.85 MiB`），目前依赖系统字体回退（PingFang SC / Songti SC / 微软雅黑）；在无中文字体的纯 Linux/英文系统下可能发生行宽轻微偏移。
5. **跨端视口验证覆盖不全**：仅实机验证了桌面端 `1920×1080` 与 `1440×900`，未对 `1280×720` 投影仪常见分辨率、平板及移动端做自动化截图回归。
6. **大体积单文件图片预算机制缺失**：当前仅对两张指定 PNG 做 JPEG 降采样，若未来接入 20+ 张 4K 截图，缺少自动 WebP 压缩与单文件体积警戒线（如 `> 8 MiB` 告警）。
7. **受保护/登录态页面采集无标准降级协议**：遇到登录页、验证码或反爬门禁时目前靠临时人工对话上传截图，尚未形成标准化的 `assets-manifest.yaml` 缺失素材申报与人工补图流程。

### 4.5 仍然高度依赖人工干预的环节

1. **品牌边界与产品聚焦决策**（例：删除 Career Radar 双品牌、仅保留 MOOWORK 哞工，放弃技术文档噪音）。
2. **演讲叙事结构与时间节奏定调**（例：用户提供 `MOOWORK-5分钟路演大纲-用户思路版.md`，确定按真实用户动线串联 14 幕）。
3. **登录态 / 私有数据页面的真实截图获取**（任何带认证墙的 SaaS 页面都必须由人工提供脱敏后的真实业务截图）。
4. **审美调性与微交互细节决策**（过渡页深浅、光标样式大小、碎片视觉质感、第 13 页改用表格而非卡片）。
5. **真实业务与用户反馈素材核验**（如 `[内测反馈待补]` 的真实内测引语、业务指标是否允许公开）。
6. **最终演讲口播稿定稿与临场演练**。

---

## 五、独立开源项目重构建议（`website-to-pitch` Blueprint）

### 5.1 将现有工作流抽象为独立 `website-to-pitch` Skill

建议把整个方法论封装为**“带 3 道人工审批门禁的 5 阶段确定性流水线”**，核心原则为 **Skill 负责编排与审美规范，CLI 脚本负责确定性采集、质检与打包**：

| 阶段 | 阶段目标 | 自动执行脚本 / 能力 | 人工门禁（Human Gate） |
| :--- | :--- | :--- | :--- |
| **Phase 1: Audit & Extract** | 读取代码仓库与/或公开 URL，提取真实能力边界、视觉 Token 与原生素材 | `cli/extract-tokens.mjs` + `cli/capture-site.mjs`（遇登录墙自动输出 `missing-assets.md` 清单请求人工补图） | **Gate 1**：确认品牌范围、事实边界与补充截图 |
| **Phase 2: Storyline** | 基于演讲时长（3/5/10/15 分钟）生成带时间配比、讲稿与证据标注的逐幕大纲 | `references/storyline-patterns.md` 模板约束 | **Gate 2**：确认大纲结构与核心卖点（防止返工） |
| **Phase 3: Style Discovery** | 生成 3 套 3–4 页差异化视觉原型并拼图对比 | `cli/render-previews.mjs` + `cli/make-contact-sheet.mjs` | **Gate 3**：选定视觉方向与舞台模式（固定 16:9 或全屏流式 Keynote） |
| **Phase 4: Build** | 基于标准化舞台引擎与可插拔交互组件库生成模块化源码 | 复用 `templates/spatial-keynote/` 或 `templates/fixed-16x9/` + 组件片段 | 可选多轮局部微调 |
| **Phase 5: QA & Bundle** | 多分辨率 CDP 质检（1920×1080 / 1440×900 / 1280×720）+ 禁词/溢出/裁切审计 + 跨平台单文件离线打包 + 隔离目录验真 + PDF 导出 | `cli/qa-deck.mjs` → `cli/bundle-standalone.mjs` → `cli/verify-isolated.mjs` → `cli/export-pdf.mjs` | 最终验收交付 |

### 5.2 建议的 GitHub 开源仓库目录结构

```text
website-to-pitch/
├── README.md                        # 项目定位、Quick Start、跨 Agent 安装指南、MOOWORK 实测案例
├── LICENSE                          # MIT License（原创引擎、CLI 与 Skill 文档）
├── THIRD_PARTY_NOTICES.md           # 显式致谢 zarazhangrui/frontend-slides (MIT) 等灵感来源与依赖许可
├── package.json                     # Node >= 22 ESM CLI，零必需重依赖（sharp/playwright-core 设为 optional）
├── SKILL.md                         # 跨 Agent 通用入口（≤ 200 行路由地图 + 5 阶段门禁协议）
├── references/
│   ├── 01-product-audit.md          # 产品逆向与事实诚实性红线（禁止虚构数据/区分已实现与规划）
│   ├── 02-design-extraction.md      # CSS Token/品牌资产提取规范与 Anti-AI-Slop 检查表
│   ├── 03-storyline-playbooks.md    # 3min / 5min / 10min 路演叙事范式与密度上限
│   ├── 04-interactive-patterns.md   # 可复用交互组件契约（碎片聚拢/放大镜/Before-After/对比矩阵/Lightbox）
│   └── 05-visual-qa-checklist.md    # 8 维浏览器视觉质检与人工审图标准
├── templates/
│   ├── spatial-keynote/             # 提炼自 MOOWORK V2：100vw×100svh 空间舞台、Iris Wipe、HUD、讲稿抽屉
│   ├── fixed-16x9/                  # 提炼自 MOOWORK V1：1920×1080 锁定画布、分步动画、双屏演讲台
│   └── components/                  # 独立可插拔交互组件（shard-converge / loupe / compare-slider / diff-matrix）
├── scripts/
│   ├── lib/
│   │   ├── cdp.mjs                  # 零依赖 Node 22+ 原生 WebSocket CDP 轻量客户端
│   │   └── find-browser.mjs         # 自动探测系统 Chrome / Edge / Playwright Chromium（跨 Win/Mac/Linux）
│   ├── capture-site.mjs             # 公开页面 2× Retina 采集（带 WebGL 静态化保护与登录墙检测）
│   ├── qa-deck.mjs                  # 参数化多分辨率截屏、溢出、破图、容器裁切、禁词审计（输出 JSON + PNG）
│   ├── make-contact-sheet.mjs       # 自动生成全页缩略图总览拼图
│   ├── bundle-standalone.mjs        # 跨平台单文件离线打包器（替代 pack-standalone.ps1，支持去重与图片压缩）
│   ├── verify-isolated.mjs          # 隔离临时目录 0 外链 & 0 破图回归验收
│   └── export-pdf.mjs               # Headless Chromium 精准 PDF 导出与页数校验
├── examples/
│   ├── moowork-5min-keynote/        # 经脱敏与授权确认的 MOOWORK 基准案例（含 pitch.config.json）
│   └── _template/                   # 新建测试网站的最小配置模板
└── tests/
    ├── cdp-qa.test.mjs              # QA 脚本自测（故意构造溢出/破图/禁词用例验证拦截有效）
    └── bundler.test.mjs             # 单文件打包与隔离目录验真自动化测试（GitHub Actions CI）
```

### 5.3 第三方依赖管理方案

1. **最终产出物（Generated HTML Deck）**：坚持 **Zero-Runtime-Dependency / Zero-CDN** 原则——所有 CSS、JS、SVG、图片均内联或本地相对路径可控，确保离线打开与十年不腐。
2. **工具链 CLI（`scripts/`）**：
   - 运行时基线锁定 **Node.js `>= 22.0.0`**（原生支持全局 `WebSocket` 与 ESM，无需安装重型 `playwright` / `puppeteer` 包即可驱动本机 Chrome/Edge/Chromium）。
   - `find-browser.mjs` 按优先级自动探测：`process.env.CHROME_PATH` → Playwright 缓存目录 → 系统已安装 Chrome / Edge / Chromium；仅在无浏览器时提示用户执行 `npx playwright install chromium`。
   - 图片压缩在 `bundle-standalone.mjs` 中采用渐进增强：优先调用可选依赖 `sharp`（MIT/Apache-2.0，支持高质量 WebP/JPEG 压缩），未安装时自动回退为纯 Node 无损 Base64 内联，保证“零安装也能跑通”。
3. **合规与版权治理**：
   - 仅允许 **MIT / ISC / Apache-2.0 / BSD** 许可证依赖；
   - 在 `THIRD_PARTY_NOTICES.md` 中清晰署名 `zarazhangrui/frontend-slides` (MIT) 的方法论启发，确保不抄袭或夹带未明示许可证的第三方 Skill 代码或字体。

### 5.4 如何保证不同 Agent 都能稳定使用

1. **遵循开放 Agent Skills 标准**：根目录提供精简的 `SKILL.md`（YAML frontmatter 仅含 `name`、`description`；正文 ≤ 200 行清晰阶段路由表），深度规则按需放入 `references/`（Progressive Disclosure），天然兼容 **Claude Code、Antigravity、Cursor、Codex、Windsurf、Gemini CLI**。
2. **用确定性 CLI 替代 Agent 私有工具**：所有截图、溢出审计、打包、隔离验证全部收敛为标准命令行接口（如 `node scripts/qa-deck.mjs --dir ./deck --config ./pitch.config.json`），返回标准退出码（`0` PASS / `1` FAIL）与结构化 JSON 报告，任何具备终端能力的 Agent 均可一致执行。
3. **人工门禁协议与平台解耦**：在 `SKILL.md` 中以自然语言 + 产物文件契约定义 3 个强制停顿点（输出 `STORYLINE.md` / `previews/contact-sheet.png` / `missing-assets.md` 后停止并等待用户确认），不依赖特定 Agent 的专有弹窗工具。
4. **提供多平台安装路径文档**：在 `README.md` 明确给出 Claude Code (`.claude/skills/`)、Antigravity (`.gemini/config/skills/`)、Cursor (`.cursor/rules/` or `.agents/skills/`)、Codex (`.agents/skills/`) 的一键安装与调用方式。

### 5.5 增加其他网站作为测试案例（Benchmark Matrix）

为验证工作流并非仅针对 MOOWORK 过拟合，建议在 `examples/` 中补充 **4 类高差异化公开开源/示例网站**作为回归基准：

| 测试用例类型 | 建议靶标特征 | 重点检验能力 |
| :--- | :--- | :--- |
| **Case 1：Warm Editorial SaaS（基准已验证）** | MOOWORK 哞工（奶油纸 + 深森林绿 + 中文多工作台 + 登录墙） | 品牌忠实度、中文字体孤行控制、登录墙人工补图协议、5 分钟全屏交互 |
| **Case 2：Dark Developer / CLI Tool** | 开源开发者工具官网（深色模式、高对比代码框、等宽字体、纯英文） | 深色主题反转适配、英文字体排版与断词、SVG 架构图可读性 |
| **Case 3：Visual / Consumer Brand** | 强摄影大图与极简文案的消费品/创意工具站 | 大图 WebP/JPEG 自动压缩与体积预算门禁、多图拼贴防变形 |
| **Case 4：Complex Data / B2B Dashboard** | 含复杂数据表、指标卡与多模块的开源 B2B 项目（如开源 BI/CRM Demo） | 高密度信息“拆分而非堆砌”原则、4×3 对比矩阵与数据诚实性拦截 |
| **Case 5：Static Docs / Single-Page Repo** | 仅有 GitHub README + 少量截图、无完整营销官网的开源项目 | 无成熟视觉站时的 3 套风格预设（Style Discovery）降级探索能力 |

每个新增测试案例均需配套一份 `pitch.config.json`（声明目标时长、禁词列表、目标分辨率集 `[1920x1080, 1440x900, 1280x720]` 与最大单文件体积上限），纳入 GitHub Actions 自动验证 `qa-deck.mjs` → `bundle-standalone.mjs` → `verify-isolated.mjs` 全链路通过。
