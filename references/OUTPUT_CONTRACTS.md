# 中间产物与输入输出契约

所有文件名是建议的通用约定，不代表本仓库已提供对应生成器。

## PRODUCT_ANALYSIS.md

记录产品名称、受众、功能、用户动线、竞争优势以及证据。每条重要主张注明：
- claim：拟呈现的事实
- status：verified / partial / planned / mock / unknown
- evidence：代码路径和行号、已授权截图、文档或用户确认；来源冲突单列
- presentation：可公开 / 待确认 / 不公开

不得把规划和示例数据当成实际能力或成果。

## DESIGN_SYSTEM.md

源 URL / 文件 / commit / 采集日期 / 屏幕与主题。记录颜色（主色、背景、文本、边框、强调、辅助色）、字体（family、weight、tracking、line-height、fallback）、空间（网格、间距、页面密度）、组件（形状、圆角、边框、阴影）、背景与图片（纹理、透明度、构图、图片原始比例）、动效与可访问性。

每一项附来源（CSS token、computed style、截图视觉观察等）和状态：extracted（精确值）/ inferred（推断）/ adapted（为路演改造）。将实际源站规则映射到演示 CSS 变量，保留调整原因。在无法访问时将准确数值标为未知，而非编造。只复用用户有权使用的资产。

## assets-manifest.yaml / missing-assets.md

建议字段：id、source、type、dimensions、license_or_permission、sensitivity、used_in、status、local_path、redaction_required。若登录墙、验证码、反自动化拒绝或素材无法访问，列出需要用户补齐的图片内容、期望分辨率和脱敏要求。禁止保存 Cookie/token/密码；禁止绕过门禁。

## STORYLINE.md

开头写受众、目标、时长、核心叙事。逐幕表：
| Scene | 一句话观点 | 证据 / 事实状态 | 视觉形式 | 时间（秒） | 讲稿提示 |
| --- | --- | --- | --- | --- | --- |
| 01 | [标题] | [来源] | [构图/动效] | [时长] | [讲稿] |

把总时长相加核验，保持信息充分且可讲完。优先产品动线/证据，非必要不写市场规模和商业指标。

## 视觉探索

previews/option-a、option-b、option-c：同品牌设计约束，不同版式与构图，每套至少覆盖封面、功能流程、关键证据/数据与结束页（根据实际课题变更）。比较图需根据浏览器渲染生成；DESIGN_OPTIONS.md 解释配色来源、布局差异、优势、风险、推荐场景。保留最终用户选择。

## QA_REPORT.md

记录实际工具及版本、文件路径、分辨率、测试方法、结果（pass/fail/not-run）、截图清单、修复项、遗留问题。若有测试断言，保存输出文本/JSON 并将其与人工截图检查分开。不能把“预计”标为 pass。

## 最终交付

源目录、可选单文件 HTML、QA 报告、播放指南和经验证的可选 PDF。不同版本独立存放；单文件由模块化源目录重新生成，避免双维护。新的通用打包/QA 工具应支持配置而非硬编码项目名。
