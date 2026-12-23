# 相关开源项目与差异研究

此文件沉淀此前研究中有助于个人复用的资料。对竞品的判断基于其公开文档和源文件的阅读，而非对同一案例实际运行的 benchmark；实现可能随版本改变。正式集成前重核版本、许可证及使用范围。

## 实战直接参考

- [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides)：MOOWORK 实际审计报告记录的唯一 GitHub Skill 方法论参考（不安装、不复制/运行代码）。启发为先探索多个可运行视觉预案、拒绝通用模板审美、控制内容密度、零依赖 HTML。
- 本机 html-slides v2.5.0：只阅读 SKILL.md / CREDITS.md；无已确认 remote 和 commit，未经进一步许可确认不得重新分发。
- 本机 slideshow / HyperFrames：评估过但未采用，因为服务型播放约束不满足当时独立离线文件目标。

## 相邻项目与可借鉴点（非实战依赖）

| 项目 | 公开文档所描述的重点 | 对本工作流的启示 |
| --- | --- | --- |
| [SlideSpeak/slide-design-skill](https://github.com/SlideSpeak/slide-design-skill) | 通用内容与风格输入、自动生成 Token、布局语法、CSS、模板、图片规则；标准化 HTML 渲染及多种质量门 | 底层设计/渲染能力成熟，可考虑集成而非重造；对其牌子 URL 机制参见下文 |
| [degausai/wonda-slides](https://github.com/degausai/wonda-slides) | 从真实品牌网站提取品牌 Token，Playwright 捕获，代码库/文档内容结合，HTML/PDF/PNG | 与本工作流品牌逆向部分最接近；值得借鉴可溯源的真实品牌提取与截图自检 |
| [superdesigndev/superdesign-skill](https://github.com/superdesigndev/superdesign-skill) | 网站提取品牌和风格资料 | 可作为外部品牌提取组件；应区分灵感与授权素材 |
| [HTML PPT Studio](https://github.com/lewislulu/html-ppt-skill) | HTML 演示主题、布局和动画的候选 | 未来需要时考虑作为渲染/模板选项，未参与本次已跑通流程 |
| [AgentBuff Presentation Skills](https://github.com/nugrahalabib/AgentBuff-Presentation-Skills) | 演示设计系统与视觉探索的候选 | 作为可选模板/设计资源；无必要时不叠加 |

## Slide Design Skill 技术对照

参考：[SKILL.md](https://github.com/SlideSpeak/slide-design-skill/blob/main/SKILL.md)、[INTEGRATION.md](https://github.com/SlideSpeak/slide-design-skill/blob/main/docs/INTEGRATION.md)、[HANDOVER.md](https://github.com/SlideSpeak/slide-design-skill/blob/main/docs/HANDOVER.md) 和 [skill-generator.ts](https://github.com/SlideSpeak/slide-design-skill/blob/main/engine/skill-generator.ts)。

该项目将品牌网址作为 StyleBrief 的一种输入，LLM 生成拥有 Token/CSS/组件模板/图像方向/布局规则的设计包，再做大纲规划与 HTML 渲染。检索时它的 HANDOVER 明确将网站自动抓取列为尚未内置的能力：宿主可提供抓取后的品牌描述；这不意味着宿主 Agent 不能配合浏览器补齐。它已经有模板校验、内容 lint、占用率等检查，因此自动配色、设计规范、HTML 渲染与 QA 并非 Website-to-Pitch 的独有创新。

本工作流的个人复用优势是把用户自己的产品源码/品牌事实、叙事、三方案确认、交互模块化实现、双屏 QA 和离线打包组织在一个可重复执行的过程里。它强调品牌与产品事实、真实 UI 和表演场景边界。不过 Wonda Slides 已覆盖十分相近的品牌提取和渲染任务，所以不能以此断言新项目具有市场唯一性。最重要的是保住已经成功运行的流程、减少返工并验证能否迁移到下一产品。

Wonda Slides 公开 Skill：[slide-generation-system/SKILL.md](https://github.com/degausai/wonda-slides/blob/main/slide-generation-system/SKILL.md)。Superdesign 参考：[WEBSITE.md](https://github.com/superdesigndev/superdesign-skill/blob/main/skills/superdesign/references/WEBSITE.md)。本仓库未复制这些文档或源码，仅保存分析与链接。
