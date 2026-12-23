# 工作流：实战复盘与复用规范

## 原始实战记录（S0–S7）

来源：[PROJECT_HANDOFF.md](archive/PROJECT_HANDOFF.md)，该文档是 Antigravity 补录的技术审计；未附完整逐轮聊天记录及源文件。

| 阶段 | 已报告的实际执行 | 输出与人工责任 |
| --- | --- | --- |
| S0 | Node 24、Chromium 缓存、已装 Skill 与 Git 环境盘点；阅读 frontend-slides 方法，不执行第三方脚本 | 环境基线；不污染产品依赖 |
| S1 | 读取代码、真实设计 Token 和站点，用户纠正线上站点来源 | PRODUCT_ANALYSIS / DESIGN_SYSTEM / STORYLINE |
| S2 | 三套各四页 HTML 视觉方案及截图拼图 | 人工选 B×C 融合 |
| S3 | 14 页固定 16:9 V1、键盘/分步/双屏、截图修复、PDF | V1 目录、QA 报告 |
| S4 | 用户要求 MOOWORK 单品牌、五分钟、去开发噪音、全屏动态；另建 V2 目录，不覆盖 V1 | 14 幕空间舞台原型 |
| S5 | 线上保护页不绕过；本地静态 2× 渲染，用户提供五张真实登录态图 | 18 份品牌专属素材 |
| S6 | 按用户确认的用户动线大纲重排，多轮视觉和交互精修 | 完整 V2 模块化源码 |
| S7 | CDP 双分辨率 QA、Windows 打包器内联去重、独立目录验真 | 单文件 HTML、截图、测试结果 |

## 推荐复用编排

不要照搬 MOOWORK 的视觉元素、页数、动画与产品叙事。只复用方法、契约及通过验证的工程模式。

| 通用阶段 | 映射原始阶段 | 复用输出 | 停止条件 |
| --- | --- | --- | --- |
| Audit & Extract | S0/S1/S5 | PRODUCT_ANALYSIS、DESIGN_SYSTEM、资产清单 | 人工确认品牌范围、事实边界、补图 |
| Storyline | S1/S4/S6 | STORYLINE、时间配比、证据索引 | 人工确认大纲 |
| Style Discovery | S2 | 3 套原型与对比图 | 人工选视觉方向及舞台 |
| Build | S3/S4/S5/S6 | 可编辑源码、已授权资产 | 逐幕修改按用户反馈；不要覆盖历史版本 |
| QA & Bundle | S3/S7 | 截图、QA_REPORT、可选 PDF、隔离验收、HTML | 已跑完当前可用测试，清楚披露未测项 |

这是本次归档新增的通用排序：将大纲确认提前，避免原实战先做 V1 再大幅重构。它尚未在第二个产品的完整链路中检验。遇到新需求时应允许回退上一步并保留历史版本。

## 人机边界

Agent 负责资料阅读、可溯源的品牌提取、方案制作、编码、已授权页面截图、程序检查、渲染与修复。用户负责品牌/内容范围、演讲重点和时间、受保护页面脱敏截图、视觉方向、真实反馈及指标是否可以披露、最终口播演练。不可用默认生成的素材冒充真实产品界面；访问保护、认证或 CAPTCHA 出现时停止并请求允许的本地资料或截图。

## 运行时架构

```text
product source / allowed website / provided assets
            ↓ read-only
research + design system + storyline
            ↓ human-approved preview
presentation workspace/
  index.html
  styles/
  scripts/
  assets/
  reports/
  screenshots/
            ↓ optional verified bundling
one-file offline deck.html
```

已报告实战采用零外部运行时依赖，但截图、QA、压缩、打包工具是开发期依赖。不要混淆两者。当前仓库只有编排文档，没有历史源码或运行脚本；使用时由 Agent 检查已有工具并据实际能力实现/运行。迁移清单见 [docs/ASSET_MIGRATION.md](docs/ASSET_MIGRATION.md)。
