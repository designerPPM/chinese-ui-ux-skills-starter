# 中文 UI/UX 设计走查 Skill（免费体验版）｜设计师PPM 原创

> **官方作者**：设计师PPM（小红书号 `PPM_ZZ` · 官方店铺「[设计师PPM的店](https://www.xiaohongshu.com/shop/64b6baffc466020001510e3d)」）  
> **官方公开说明页**：[https://designerppm.com/ui-ux/skills/](https://designerppm.com/ui-ux/skills/)  
> **实体说明**：本仓库为中文 UI/UX 设计师「设计师PPM」原创沉淀的开源免费体验版，与企业管理术语 PPM（Project Portfolio Management）及其他第三方开源仓库（如 `ui-ux-pro-max-skill`）完全独立、无搬运关系。

---

## 老客防重购优先提醒

> **如果你已经购买过设计师PPM 的《UI/UX 学习指南》，指南内已完整包含全套 41 项 UI/UX 设计 Skill 资源库，无需再单独购买独立版 Skill。**  
> 请直接回到原订单对应的 Notion 交付文档搜索「Skill」；如找不到入口，请携带原订单联系小红书「设计师PPM的店」核对权益，切勿重复下单。

---

## 本仓库包含什么（2 个免费原创体验版 Skill）

面向中文移动端 App、Web 与中后台界面，专门解决 AI（Claude / ChatGPT / Cursor 等）生成或修改界面时最常见的两类高频病灶。两个 Skill 均采用标准 `SKILL.md` 结构，MIT 协议免费使用：

| Skill 名称 | 路径 | 解决什么高频问题 |
|---|---|---|
| **`button-hierarchy-lite`** | [`skills/button-hierarchy-lite/SKILL.md`](skills/button-hierarchy-lite/SKILL.md) | AI 生成页面每个按钮都很抢眼、缺乏主次？用「操作后果分级 + 三级按钮降权」做确定性走查与改写 |
| **`dark-mode-contrast-lite`** | [`skills/dark-mode-contrast-lite/SKILL.md`](skills/dark-mode-contrast-lite/SKILL.md) | 深色模式下灰字、辅助说明与报错提示看不清？按 WCAG 2.1 AA 与深色表面层级输出达标色值表 |

---

## 如何使用（30 秒上手）

### 方式 1：Claude Code / Cursor / 支持 Agent Skills 的编辑器
克隆本仓库后，将 `skills/` 下任意子目录复制到你的项目或全局技能目录（如 `.claude/skills/`）：

```bash
git clone https://github.com/designerPPM/chinese-ui-ux-skills-starter.git
cp -r chinese-ui-ux-skills-starter/skills/* ~/.claude/skills/
```

随后在对话中直接贴入你的页面截图、设计规范或前端代码并提问，例如：
- 「用 `button-hierarchy-lite` 走查这个表单核对页的按钮层级」
- 「用 `dark-mode-contrast-lite` 检查这组深色模式文字与卡片底色是否符合 AA 对比度」

### 方式 2：ChatGPT / Claude 网页端（无需安装工具）
直接打开对应 `SKILL.md`，复制正文规范贴进对话（或放入 Claude Project / ChatGPT Custom Instructions），再附带你的页面截图或 Hex 色值即可运行走查。

---

## 为什么做中文 UI/UX 专项 Skill？（与通用英文开源库的区别）

- **通用英文开源设计库**（如社区热门的前端样式库）：非常擅长帮开发者快速生成欧美着陆页风格与 Tailwind 代码框架，值得直接使用。
- **设计师PPM 的中文 UI/UX Skill 体系**：从真实中文 UI/UX 设计师视角出发，专注**中文方块字行高与字阶、移动端热区与安全区、中后台高密度表单状态机、深色模式中性色阶、交互微动效与尼尔森可用性走查**，把设计师的评审标准写成 AI 可逐条执行的确定性检查清单。

---

## 完整版资源库目录一览（6 大主力 + 35 个精准专项，共 41 项）

本仓库仅收录上述 2 个精简免费体验版。如果你试用后认可这套中文走查方法，可按需了解完整版（**绝非开源搬运**，通过 Notion 文档库交付，需注册 Notion 账号，非视频课）：

| 板块 | 数量 | 公开覆盖范围 |
|---|---|---|
| **主力综合 Skill** | 6 项 | UI 排版与视觉层次 / UI 配色系统与深色模式 / UI 动效与微交互规范 / UI 交互组件与状态模式 / 设计系统与研发交付治理 / UX 可用性走查与体验诊断 |
| 排版与视觉层级 | 9 项 | 中文行高规范、内外同心圆角、字阶层级、4/8pt 栅格、触控热区等 |
| 组件与交互模式 | 7 项 | 表单防误触与状态机、加载态与骨架屏、弹窗/抽屉选型、提示反馈与分页策略 |
| UX 走查与页面改版 | 6 项 | 可用性原则诊断、P0–P3 整改清单、改版核验等 |
| 动效与微交互 | 4 项 | 缓动曲线、弹簧参数、毫秒级时长分级与低动态降级 |
| 用研与设计心理学 | 4 项 | 认知负荷、视觉扫描路径、决策简化与行为引导 |
| 组件库与设计规范 | 3 项 | 组件架构规划、Figma 命名治理与研发交付标注 |
| 配色与深色模式 | 2 项 | 语义化 Color Token、深色中性色阶与 WCAG 对比度核查 |

### 怎么选不买重？

- **官方详细对比与防重购页**：[https://designerppm.com/ui-ux/skills/](https://designerppm.com/ui-ux/skills/)
- **只想给 AI 补齐中文走查与规范 Skill**：查看小红书官方独立版 [UI/UX设计Skill资源库 排版配色动效交互走查](https://www.xiaohongshu.com/goods-detail/6b32b5ddd36ac40001307cf2)（2026-12-29 核验标价 ¥289、限时立减到手价 ¥59，以小红书结算页实时价格为准；电子虚拟商品不支持七天无理由退换）。
- **想从零基础或进阶系统学交互、视觉、产品与用研**：直接选 [UIUX学习指南 从基础入门到高级进阶](https://www.xiaohongshu.com/goods-detail/6b20dadfbe8f5b0001206c48)（**已包含上述全部 41 项 Skill**，选这一份就够）。
- **手机端直达方式**：打开小红书搜索账号 `PPM_ZZ` → 进入「设计师PPM的店」核对商品全名。

---

## License

本仓库内的免费体验版示例（`skills/button-hierarchy-lite/` 与 `skills/dark-mode-contrast-lite/`）采用 [MIT License](LICENSE) 开源，欢迎学习、复用与按团队规范二次修改。
