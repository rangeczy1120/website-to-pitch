# Website-to-Pitch

Turn your own product website and codebase into a branded, presentation-ready HTML deck.

从已有产品网站及代码库出发，提取真实品牌设计语言，策划路演叙事，生成可交互、可离线播放的 HTML 幻灯片。**项目的首要目标是沉淀一套能反复使用的个人工作流，而非重造通用幻灯片引擎。**

> **当前版本：v0.1 工作流归档（2026-12-23）**  
> MOOWORK 实战已验证从分析、设计探索、制作到浏览器质检和离线封装的完整闭环（依据 Antigravity 交接报告）。本仓库当前发布的是可由 Agent 执行的工作流说明与迁移资料；原始演示源码、素材、CDP 脚本及打包器尚未导入，不能把归档视为已可直接执行的 CLI。通用入口为 [SKILL.md](SKILL.md)，尚未验证在第二个产品上的一键复现。

## 快速开始

在 Antigravity 中打开待展示产品的代码库，将此仓库放在 Agent 可读的目录；也可以直接打开本仓库工作区，并授权访问产品的本地源码或公开网址。请 Agent 读取 [SKILL.md](SKILL.md)，使用 [一键调用提示词](prompts/run.md) 并替换输入。没有产品源码时可以只提供 URL，但事实和视觉提取的精度可能下降。

首次使用时，按需配置 Node 与可用 Chromium，先确认实际环境能完成截图和质检；不要盲目安装所有相关 Skill。参考 [运行与复用指南](docs/USAGE.md)。如现成的原始脚本尚未迁移，由 Agent 在当前产品的演示输出目录中新建所需实现并实际测试，不应声称本仓库已经提供这些 CLI。

```mermaid
flowchart TD
  A[产品与品牌审计] --> G1{确认产品边界与缺失素材}
  G1 --> B[路演叙事与时间分配]
  B --> G2{确认大纲}
  G2 --> C[三套视觉原型]
  C --> G3{选定视觉与舞台}
  G3 --> D[模块化 HTML 交互式制作]
  D --> E[浏览器双屏 QA 与离线打包]
  E --> F[源码 + 单文件 HTML + 质检报告]
```

该五阶段流程是根据实战整理的通用编排；三个确认节点旨在降低 MOOWORK 实战中因品牌与叙事调整产生的返工，并非已经测试过的自动调度系统。

## 已验证的案例：MOOWORK

- V1：14 页固定 16:9 路演、截图质检及 PDF。
- V2：5 分钟、14 幕纯 MOOWORK 全屏交互式演示；模块化 HTML/CSS/JS 与离线单文件双形态交付。
- Antigravity 报告记录：1920×1080 与 1440×900 无水平溢出；17/17 图片加载；12/12 碎片未裁切；Lightbox 正常；无外链图片或脚本/样式标签；最终文件 3.85 MiB。

详细见 [案例记录](examples/moowork/README.md) 与 [原始交接文档](archive/PROJECT_HANDOFF.md)。这些是历史实测报告，当前仓库并未重新运行该测试。登录态截图、私有产品数据、独立 HTML 和源码附件均未打包进来。

## 仓库导航

| 资产 | 作用 |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent 入口、顺序、约束和人工确认节点 |
| [WORKFLOW.md](WORKFLOW.md) | 实际 S0–S7 流程与通用五阶段的映射 |
| [执行提示词](prompts/run.md) | 直接复制给 Agent 的调用入口（重构版，非原逐轮聊天记录） |
| [输出契约](references/OUTPUT_CONTRACTS.md) | 产品分析、品牌 Token、大纲、样板与 QA 的标准模板 |
| [视觉与交互规则](references/DESIGN_AND_INTERACTION.md) | 固定 16:9 / 全屏模式与交互迁移 |
| [质量验收](references/QA_CHECKLIST.md) | 浏览器测试、隔离验收、披露要求 |
| [复用指南](docs/USAGE.md) | 实际运行方式、替换参数、平台与访问边界 |
| [待迁移清单](docs/ASSET_MIGRATION.md) | 原始文件、脚本与实现迁移顺序 |
| [路线图](docs/ROADMAP.md) | 已验证、待迁移、未来迭代及验收标准 |
| [相关项目](docs/RELATED_PROJECTS.md) | 竞品比较、参考资料及可复用能力 |
| [第三方声明](THIRD_PARTY_NOTICES.md) | 实际参考/测试/未来可选集成的区分 |
| [配置样例](examples/_template/pitch.config.json) | 下一项目的输入示例，非现有 CLI 参数实现 |
| [变更记录](CHANGELOG.md) | 版本历史与待补资产 |

## 私有孵化

先保留私有仓库，待原团队素材授权、依赖许可证及内部路径清理完成后再考虑公开。无现成开源许可授权；未来公开时再决定对原创工作流采用何种许可证（建议评估 MIT）。
