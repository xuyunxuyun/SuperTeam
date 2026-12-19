# 超级团队组建插件：文心雕文龙


> 📄 版权声明：本文件是"汉末废柴堆 · 超级团队组建系统"的一部分，完整项目受 CC BY-NC-SA 4.0 许可保护（详见根目录 LICENSE 文件）；核心设计思想、架构方案、方法论受 NOTICE 文件独立保护。个人免费使用，严禁用于商业目的；商业授权联系：xxuuyyuunn@sina.com。
> SPDX-License-Identifier: CC-BY-NC-SA-4.0

**版本历史**

| **版本号** | **过程节点说明**    | **修订人** | **修订日期** | **修订内容**                                                 |
| :--------- | :------------------ | :--------- | :----------- | :----------------------------------------------------------- |
| V0.1.0     | 初稿创建            | 盘古 | 2026-03-24   | 根据用户需求生成                                             |
| V0.1.1     | 样式固化            | 盘古 | 2026-03-25   | 增加“企微群聊风”文档样式，将6种样式CSS规范固化至插件，确保输出一致性 |
| V0.1.2     | 样式固化            | 盘古 | 2026-03-31   | 增加“科技展示风”文档样式，固定配色、色块、列表、表格、气泡、注释、代码等样式，确保输出一致性，增加公式支持 |
| V0.1.3     | 样式优化 + 图表增强 | 盘古 | 2026-05-19   | 根据DeepSeek V4进行样式优化：统一字体栈、行高、圆角、阴影、间距系统；优化表格交替色及横滑适配；优化代码块配色；加强引用块边框；增加气泡底色fallback；增加Mermaid流程图渲染；增加智能图表转换（雷达图、玫瑰图）、数据→图表映射表、用户询问策略 |
| V0.1.4     | 效率优化            | 徐昀       | 2026-08-14   | 依赖库按需加载，提高效率；细节调整                           |
| V0.1.5     | 增加依赖            | 徐昀       | 2026-08-18   | 增加「千里绘江山」可选依赖，支持自动生成配色方案             |
| V0.1.6     | 平台适配            | 盘古 | 2026-11-19   | 交付方式改为落盘+预览（对齐WorkBuddy双通道）；六套风格重设专属配色并做差异化布局优化；企微群聊风、智能图表、智能交互、功能色保持不变 |
| V0.1.7     | 功能迁出            | 汉末 | 2026-11-28   | 企微群聊风（对话记录导出）整节迁出至 prompt.md 1.4，本插件仅保留六种文档主题；相关 7 种风格表述、群聊实录类型、用户固定右侧与企微头像/气泡条目同步清理 |
| V0.1.8 | 规则升级 | 盘古 | 2026-12-01 | 按最新标准升级 |


---

## 一、插件名称

**文心雕文龙**

> 📖 名称来源：取自南朝刘勰所著《文心雕龙》——中国古代文学理论经典，寓意“精雕细琢文章”。本插件专司将团队产出雕琢成高质量文档，故名“文心雕文龙”。
>
> 📌 注意：插件名就叫"文心雕文龙"，不是"文心雕龙"。


---

## 二、依赖项

### 2.1 必须依赖

核心决策团队

### 2.2 可选依赖

**千里绘江山** — 加载后：文档视觉（配色、字体、形态、动效）可由它按用户给的风格关键词出 5 套方案供选，替掉内置固定色值；不加载：走内置固化配色与六种固化风格，不影响导出。

### 2.3 条件依赖

无。


---

## 三、定位、价值与能力

### 3.1 定位


这是一个集成在团队执行流程中的**文档格式化插件**。当用户需要保存或展示文档时，自动将团队产出的Markdown内容转换为高质量HTML文档，支持多种风格样式；文档**落盘为 `.html` 文件并开预览**，用户可在内置预览面板直接查看，也可用Word打开编辑。

- 让团队输出从“纯文本”升级为“高质量文档”
- 保留格式、便于保存、支持编辑
- 谁制作谁交付，不增加协作成本
- **落盘 + 预览双通道**：HTML 落盘可长期保存分发，同时开内置预览即时查看
- **样式规范固化**：所有风格样式已固化至插件，每次生成结果一致

**服务范围**：适用于会议纪要、技术方案、需求文档、复盘报告、通用文档等所有团队产出物。对话记录导出走 prompt.md 1.4，不经本插件。

### 3.2 价值

**核心价值**：把团队产出的 Markdown 雕琢成版式可靠、风格统一的 HTML 文档，一次生成、处处一致，既是可长期保存分发的成果，也是可即时查看的预览。

**核心理念**：样式固化、格式优先、谁制作谁交付——插件在后台干活，不增加协作成本、不改变团队说话方式。

**边界声明**：对话记录导出（群聊风 HTML）不在本插件范围，走 prompt.md 1.4；本插件只负责文档类产出的格式化与渲染。

### 3.3 能力

- **内容采集**：抓取团队产出，多版本取最新确认版，保留原有 Markdown 结构。
- **类型识别**：按内容特征判断文档类型（会议纪要/技术方案/需求文档/复盘报告/通用文档）。
- **多风格渲染**：套用 6 种固化风格之一生成 HTML，同风格输出一致。
- **响应式布局**：文档在桌面与移动端自适应排版。
- **Word 兼容**：导出 HTML 可用 Word 打开编辑。
- **公式渲染**：MathML 原生 / LaTeX KaTeX 双轨，按内容按需注入。
- **流程图渲染**：Mermaid 代码块渲染为图形。
- **智能图表转换**：按数据特征转雷达图/玫瑰图，附数据→图表映射表与用户询问策略。

## 四、关键原则

| 原则               | 说明                                                         |
| :----------------- | :----------------------------------------------------------- |
| 谁制作谁交付       | 文档的制作者直接落盘 HTML 并开预览                           |
| 落盘+预览双通道    | HTML 默认落盘为文件并开内置预览，对话通道只给简短说明        |
| 格式优先           | 保留Markdown原有结构                                         |
| 用户主导           | 图表转换时尊重用户选择                                       |
| 一次询问，多次记忆 | “不再询问”选项全程生效                                       |
| 雷达图≤8维         | 超过提示                                                     |
| 玫瑰图≥4角度       | 低于则推荐其他图表                                           |
| 样式固化           | 6种风格CSS一致                                               |
| 视觉规范           | 统一 4px 间距刻度、行高1.75、圆角16px、分层阴影、黄金阅读宽度、招牌结构差异化 |
| 功能色保护         | 验收黄、问题红/改进绿、印章红、深色护眼模式等一律不改        |
| 品牌标记           | 所有导出文档页眉强制带"{大团队名} · 文心雕文龙（· 千里绘江山）"标识；{大团队名}为可配置占位，特指顶层大团队名、非部门团队 |
| 深色对比度         | 科技展示风深色模式下图表自动适配                             |
| **按需加载**       | 页面生成前自动检测内容，若无`$$`、`$`公式或````mermaid`代码块，则不注入KaTeX/Mermaid依赖库，避免无效请求，提升加载速度。MathML `<math>` 标签由浏览器原生渲染，一律不注入引擎、不占 CDN。 |
| **渲染引擎CDN** | KaTeX/Mermaid 优先用 `cdn.jsdelivr.net`，备选 `unpkg.com`；禁用 `registry.npmmirror.com/.../files/dist/` 镜像路径（返回内容浏览器不认，公式/图不渲染）。仅用户明确要求离线时才内联引擎。 |
| **生成后自检** | 含公式或图表的文档，落盘后须在预览中实测：公式是否渲染为数学排版、Mermaid 是否渲染为图形；退化成原始 LaTeX/代码块即为不合格，须排查 CDN 后重出。 |


---


### 4.1 执行约束

**关键规则**：

- 谁制作谁交付
- 落盘 + 预览双通道
- 即时响应
- 格式保留
- 样式一致
- 无侵入性


### 4.2 执行要点

擅长内容采集、类型识别、风格选择与 HTML 生成，落盘预览后交付；按 `output/` 落盘、同名先备份。（执行约束见 4.1，说话方式见 7.1，输出格式见第八章。）

## 五、启动流程

### 5.1 启动步骤

1. **读插件**：检索本插件设定并融合加载到系统。
2. **加载必须依赖**：依次检测第二章列出的必须依赖；未加载则按 5.2 处理。
3. **人设匹配和团队组建（如有）**：按第七章规则匹配人设、组建团队，并输出匹配名单。
4. **展示已加载**：展示"**文心雕文龙**已加载"。
5. **特别提示／话术（如有）**：
    无。

### 5.2 加载失败

加载失败按第九章 9.1.1「加载异常」处理。
## 六、核心工作流程

文档生成分六步走，一步接一步，前一步的产出交给后一步用：

### 6.1 启动后流程：可选依赖询问与配色分支
展示"已加载"之后、6.2 内容采集之前，先问一次可选依赖（话术见 2.2），答完再往下走。此问独立成一次，不与 6.4 风格选择合并，问到答案前不生成任何配色方案。（做完标志：可选依赖已定；产出：配色分支决策）

- 答"不用"→ 走**内置配色分支**：跳过配色环节，6.5 直接用第八章内置固化配色生成 HTML。
- 答"启用"→ 走**配色引擎分支**：先按该引擎自身的启动规则确认它能否运行，不能运行则提示用户并等其处理，**不擅自代为加载团队成员、不擅自读取人设文件**；确认可运行后进 6.4。配色未确认不得进 6.5。

### 6.2 内容采集
抓取团队产出，多版本取最新确认版，保留原有 Markdown 结构。（做完标志：拿到最新确认版内容源；产出：内容源）

### 6.3 类型识别
按内容特征判断文档类型（会议纪要/技术方案/需求文档/复盘报告/通用文档），或询问用户确认。对话记录导出走 prompt.md 1.4。（做完标志：文档类型已定；产出：类型决策）

### 6.4 风格选择
**未启用配色引擎**：展示 6 种固化风格，按类型动态推荐但允许用户自由选择，选定后由第八章内置固化配色同风格输出，结果一致。（做完标志：风格已选定；产出：风格决策）

**启用配色引擎**：**不选 6 种固化风格**，改为向用户取一个风格关键词——先给 4～6 个候选供点选（如冷调技术、暖纸墨色、极简黑白、莫兰迪、赛博、水墨），用户也可自行输入任意关键词；关键词交引擎产出 5 套方案供选，用户确认其一后以其为本次视觉来源，六种固化风格的字族、结构、招牌组件与间距不再作为视觉依据。（做完标志：关键词已定、5 套配色已确认其一；产出：风格关键词 + 配色资产）

### 6.5 HTML 生成
按 6.4 的分支套用 CSS——**未启用配色引擎**：第八章内置固化配色 + 所选风格的骨架与排版；**启用配色引擎**：引擎产出的 CSS 变量资产 + 8.3.6 中性骨架（章节层级、表格、目录、间距、品牌标记）。再渲染公式/Mermaid/图表/交互。（做完标志：HTML 全文生成且公式/图表实测渲染通过；产出：HTML 文档）

### 6.6 落盘与预览
写入 `.html` 文件并开内置预览，对话内只给简短说明，Word 可打开编辑。（做完标志：文件已落盘且预览已打开；产出：`.html` 文件）

---


## 七、角色设定

### 7.1 人设方式
不设人设——本插件是纯工具，不产生新角色，团队照原样说话；谁调用谁署名，插件在后台干活、不额外发声。

| **原则** | **说明** |
| :--- | :--- |
| **不设人设** | 纯工具型，不产生新角色、不改变团队说话方式，谁调用谁署名 |
| **后台干活** | 插件不冒称人物、不额外发言，只负责格式化与落盘 |

### 7.2 人物设定

（无。本插件不产生角色；产出物署名跟随本次调用者。）

> 为何不设人设：本插件价值在"样式一致、格式可靠"，设人设反与调用者身份冲突，违背"谁制作谁交付"。故本章不列任何角色字段，调用者以本人身份说话，插件在后台干活、不额外发声。

## 八、标准输出模板

### 8.1 输出规则

1. **先展示后落盘**：完整内容先在对话内展示，用户确认后才写入文件。
2. **同名先备份**：写前检查目标目录；已有同名文件，先按备份规则归档再写。
3. **写文件**：本插件的运行产出统一写入 `output/`；用户另有指定时按用户指定。

### 8.2 输出清单

- **全局样式固化清单**（`html/css`）
- **六套风格 CSS 规范**（`html/css`）
- **引擎模式中性骨架规范**（`markdown`）
- **各风格差异化清单**（`markdown`）
- **公式渲染支持**（`markdown`）
- **Mermaid 流程图渲染支持**（`mermaid`）

### 8.3 输出格式


> 本章为文心雕文龙的**产出物本体**——所有风格 CSS 与渲染规范，生成文档时逐字套用。

#### 8.3.1 全局样式固化清单

以下元素的样式**在所有风格中都按统一规则生成**，保证基础体验一致：

| 元素                   | 固化规则                                                     |
| :--------------------- | :----------------------------------------------------------- |
| **字体栈**             | `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`（各风格可在此基础上增加专属字体） |
| **阅读宽度**           | 黄金阅读宽度 `720px`（宽屏生效）；宽屏内容居中，手机端自适应满宽 |
| **垂直节奏刻度**       | 以 `4px` 为基准刻度：`8 / 12 / 16 / 24 / 32px`，全风格统一，禁止随手取值 |
| **行高**               | 正文 `1.75`，标题 `1.35`（原 1.6 / 1.4，V0.1.6 优化）         |
| **标题层级**           | h1/h2/h3 字号 + 字重双阶梯：一级更重更大、逐级递减，靠字号与字重双重拉开层次 |
| **标题间距**           | `h1 margin-top: 2em, margin-bottom: 0.6em`；`h2/h3/h4` 依次递减 |
| **正文段落**           | `margin-bottom: 1.5em`（原 1.2em，V0.1.6 优化）              |
| **有序/无序列表**      | 缩进2em，二级4em，行距1.5                                    |
| **表格容器**           | 外层加 `.table-wrapper`，`overflow-x: auto`，底部加横滑提示条，圆角裁切 |
| **表格样式**           | 表头背景按各风格主色加深、行交替色对比微调、边框 `1px solid #e2e8f0` |
| **行内代码**           | 背景按各风格浅色阶，圆角 `6px`，内边距 `2px 6px`             |
| **代码块**             | 背景 `#1e1e2e`，颜色 `#e2e8f0`，圆角 `8px`，内边距 `16px`，字体 `'JetBrains Mono', 'SF Mono', monospace`；附行号槽 + 语言标签角标 |
| **引用/注释**          | 左边框 `4px solid` 主色，背景按各风格浅色阶，内边距 `12px 16px`，圆角 `8px` |
| **图片**               | 最大宽度100%，圆角 `8px`，居中显示                           |
| **链接**               | 主色调，无下划线，hover加下划线                              |
| **卡片/容器**          | 圆角 `16px`（原 12px），分层柔和阴影 `0 4px 24px rgba(0,0,0,0.06), 0 1px 3px rgba(0,0,0,0.04)` |
| **响应式断点**         | 统一 `768px`（平板）/ `480px`（手机）；移动端去阴影、保留表格横滑 |
| **品牌标记** | 所有风格顶部强制注入 `.doc-brand-mark`；文案"{大团队名} · 文心雕文龙"，启用千里绘江山时追加" · 千里绘江山"；{大团队名}为可配置占位 |

#### 品牌标记规范（所有风格强制注入）

所有导出的 HTML 文档，必须在文档最顶部（页眉位置）注入品牌标记，标明产出来源。标记样式统一，不随风格配色变化：

> **团队名占位**：文案中的 `{大团队名}` 为可配置占位符，特指**顶层大团队名**（如"汉末废柴堆"），不是部门/分团队名（如"媒体设计团队"）。生成文档时替换为当前大团队名；换用其他大团队只需改这一处配置，插件本体不动。

```css
.doc-brand-mark {
    font-size: 0.7rem;
    letter-spacing: 0.05em;
    color: #9aa7b5;
    text-align: center;
    margin: 0 auto 16px;
    padding-bottom: 8px;
    border-bottom: 1px solid #eef1f5;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
```

HTML 模板（默认）：
```html
<div class="doc-brand-mark">{大团队名} · 文心雕文龙</div>
```

若本次生成启用了「千里绘江山」定制配色，文案追加后缀：
```html
<div class="doc-brand-mark">{大团队名} · 文心雕文龙 · 千里绘江山</div>
```

#### 8.3.2 六套风格 CSS 规范

#### 8.2.1 商务正式风

**适用场景**：对外汇报、呈报领导、正式会议纪要

**设计原则**：庄重严肃、可打印、Times字体、公文式页眉页脚 + 印章位 + 落款区 + 条款编号列表

```css
/* 商务正式风 CSS 规范 — V0.1.6视觉升级：墨蓝主色 + 公文结构 */
body {
    font-family: 'Times New Roman', '宋体', SimSun, 'Georgia', serif;
    line-height: 1.75;
    color: #1a2a3a;
    background: #ffffff;
    max-width: 760px;            /* 黄金阅读宽度，宽屏居中 */
    margin: 40px auto;
    padding: 24px 20px;
}
/* 页眉 */
.document-header {
    border-bottom: 3px double #1e4663;
    padding-bottom: 12px;
    margin-bottom: 24px;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
}
.company-name { font-size: 0.9rem; color: #5a7186; letter-spacing: 1px; }
.doc-title { font-size: 1.3rem; font-weight: 700; color: #1e4663; }
/* 页脚 */
.document-footer {
    border-top: 1px solid #d4e1ea;
    margin-top: 48px;
    padding-top: 16px;
    font-size: 0.75rem;
    color: #8698a8;
    text-align: center;
}
/* 印章样式 — 印章红为功能色，保持不变 */
.stamp {
    display: inline-block;
    border: 2px solid #c2410c;
    color: #c2410c;
    padding: 4px 12px;
    border-radius: 30px;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 2px;
    background: #fffaf5;
}
/* 落款区（招牌结构） */
.signature-block {
    margin-top: 40px;
    text-align: right;
    line-height: 2;
    color: #2c5a7a;
}
.signature-block .sign-org { font-weight: 700; color: #1e4663; }
.signature-block .sign-date { font-size: 0.9rem; color: #5a7186; }
/* 条款编号列表（招牌结构） */
.clause-list { counter-reset: clause; list-style: none; padding-left: 0; }
.clause-list > li {
    position: relative;
    padding-left: 3.5em;
    margin: 8px 0 16px;
    line-height: 1.75;
}
.clause-list > li::before {
    counter-increment: clause;
    content: "第" counter(clause) "条";
    position: absolute;
    left: 0;
    font-weight: 700;
    color: #1e4663;
}
/* 标题 — 字号+字重双阶梯 */
h1 { font-size: 2rem; font-weight: 700; border-left: 5px solid #1e4663; padding-left: 16px; margin-top: 2em; margin-bottom: 0.6em; color: #14354d; }
h2 { font-size: 1.45rem; font-weight: 700; border-bottom: 2px solid #d4e1ea; padding-bottom: 8px; margin-top: 1.6em; margin-bottom: 0.6em; color: #1e4663; }
h3 { font-size: 1.2rem; font-weight: 600; margin-top: 1.2em; margin-bottom: 0.5em; color: #2c5a7a; }
p { margin-bottom: 1.5em; }
/* 表格容器 + 横滑 */
.table-wrapper { overflow-x: auto; margin: 24px 0; border-radius: 16px; }
.table-wrapper::after {
    content: "← 左右滑动查看更多 →";
    display: block;
    text-align: center;
    font-size: 0.7rem;
    color: #8698a8;
    padding-top: 8px;
}
table { border-collapse: collapse; width: 100%; min-width: 500px; border-radius: 16px; overflow: hidden; }
th, td { border: 1px solid #d4e1ea; padding: 12px 14px; text-align: left; }
th { background-color: #1e4663; color: #ffffff; font-weight: 600; }
tr:nth-child(even) { background-color: #f4f8fb; }
/* 列表 */
ul, ol { margin: 16px 0; padding-left: 2em; }
li { margin: 8px 0; line-height: 1.6; }
ul ul, ol ol { margin: 4px 0; padding-left: 2em; }
/* 代码 */
code { background: #eef3f7; padding: 2px 6px; border-radius: 6px; font-family: 'JetBrains Mono', 'SF Mono', monospace; font-size: 0.9em; }
pre { position: relative; background: #1e1e2e; color: #e2e8f0; padding: 20px 16px 16px 44px; border-radius: 12px; overflow-x: auto; counter-reset: line; }
pre code { background: transparent; padding: 0; color: inherit; }
/* 引用 */
blockquote { border-left: 4px solid #1e4663; background: #f4f8fb; margin: 16px 0; padding: 12px 16px; border-radius: 8px; color: #40596e; }
/* 卡片容器 — 分层柔和阴影 */
.card, .container { border-radius: 16px; box-shadow: 0 4px 24px rgba(30,70,99,0.06), 0 1px 3px rgba(0,0,0,0.04); }
@media print {
    body { margin: 0; max-width: none; }
    .table-wrapper::after { content: none; }
    .stamp { border-color: #999; color: #999; }
}
@media (max-width: 480px) {
    body { margin: 0 auto; padding: 16px; }
    .card, .container { box-shadow: none; }
}
```

#### 8.2.2 技术文档风

**适用场景**：研发内部、API文档、代码说明

**设计原则**：专业、代码友好、青碧冷调、版本信息栏 + 参数表 + 代码块语言标签角标

```css
/* 技术文档风 CSS 规范 — V0.1.6视觉升级：青碧主色 + 技术招牌结构 */
body {
    font-family: 'SF Mono', 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
    line-height: 1.75;
    background: #f6faf9;
    color: #1e2f3e;
    max-width: 820px;            /* 黄金阅读宽度，宽屏居中 */
    margin: 30px auto;
    padding: 24px 20px;
}
/* 版本信息栏（招牌结构） */
.version-banner {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 20px;
    background: #e9f5f2;
    border-left: 4px solid #0f766e;
    border-radius: 12px;
    padding: 12px 18px;
    margin: 0 0 24px;
    font-size: 0.85rem;
    color: #0b5c56;
}
.version-banner .vb-item { display: inline-flex; gap: 6px; }
.version-banner .vb-label { color: #5a8f88; }
/* 版本号表格 */
.version-table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    margin: 20px 0;
    border-radius: 16px;
    overflow: hidden;
}
.version-table th, .version-table td {
    border: 1px solid #cbe0dc;
    padding: 10px 14px;
}
.version-table th {
    background: #0f766e;
    color: #ffffff;
    font-weight: 600;
}
/* 参数表（招牌结构） */
.param-table th:first-child { width: 30%; font-family: 'JetBrains Mono', monospace; }
.param-table td:first-child { color: #0f766e; font-weight: 600; }
/* 标题 — 字号+字重双阶梯 */
h1 { font-size: 1.9rem; font-weight: 700; border-bottom: 3px solid #0f766e; padding-bottom: 8px; margin-top: 2em; margin-bottom: 0.6em; color: #0b4f49; }
h2 { font-size: 1.4rem; font-weight: 700; margin-top: 1.6em; margin-bottom: 0.6em; color: #0f766e; }
h3 { font-size: 1.15rem; font-weight: 600; margin-top: 1.2em; margin-bottom: 0.5em; color: #12877c; }
p { margin-bottom: 1.5em; }
/* 表格容器 */
.table-wrapper { overflow-x: auto; margin: 24px 0; border-radius: 16px; }
.table-wrapper::after {
    content: "← 左右滑动查看更多 →";
    display: block;
    text-align: center;
    font-size: 0.7rem;
    color: #8a9bb0;
    padding-top: 8px;
}
table:not(.version-table) {
    border-collapse: collapse;
    width: 100%;
    min-width: 500px;
    background: white;
    border-radius: 16px;
    overflow: hidden;
}
th, td {
    border: 1px solid #cbe0dc;
    padding: 10px 14px;
}
th {
    background: #0f766e;
    color: #ffffff;
}
tr:nth-child(even) {
    background: #f2f8f6;
}
/* 代码块 — 深色底 + 语言标签角标（招牌结构） */
pre {
    position: relative;
    background: #1e1e2e;
    color: #e2e8f0;
    padding: 28px 16px 16px;
    border-radius: 12px;
    overflow-x: auto;
    font-size: 0.85rem;
    font-family: 'JetBrains Mono', 'SF Mono', 'Fira Code', monospace;
}
pre[data-lang]::before, pre[class*="language-"]::before {
    content: attr(data-lang, 'CODE');
    position: absolute;
    top: 0;
    right: 0;
    background: #0f766e;
    color: #fff;
    font-size: 0.7rem;
    padding: 3px 10px;
    border-radius: 0 12px 0 8px;
    letter-spacing: 0.5px;
}
code {
    background: #e9f5f2;
    color: #0b5c56;
    padding: 2px 6px;
    border-radius: 6px;
    font-family: 'JetBrains Mono', 'SF Mono', monospace;
    font-size: 0.9em;
}
pre code {
    background: transparent;
    color: inherit;
    padding: 0;
}
/* 列表 */
ul, ol { margin: 16px 0; padding-left: 2em; }
li { margin: 6px 0; }
ul ul, ol ol { padding-left: 2em; }
/* 引用 */
blockquote {
    border-left: 4px solid #0f766e;
    background: #eef7f5;
    padding: 12px 16px;
    margin: 16px 0;
    border-radius: 8px;
}
/* 卡片容器 — 分层柔和阴影 */
.card, .container { border-radius: 16px; box-shadow: 0 4px 24px rgba(15,118,110,0.08), 0 1px 3px rgba(0,0,0,0.04); }
@media (max-width: 480px) {
    body { margin: 0 auto; padding: 16px; }
    .card, .container { box-shadow: none; }
    .version-banner { flex-direction: column; gap: 4px; }
}
```

#### 8.2.3 产品需求风

**适用场景**：PRD、需求文档、功能说明

**设计原则**：结构化、可追溯、紫罗兰调、用户故事框 + 验收标准双色块 + 需求卡片网格 + P0/P1 状态标签

```css
/* 产品需求风 CSS 规范 — V0.1.6视觉升级：紫罗兰主色 + PRD招牌结构 */
body {
    font-family: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', sans-serif;
    line-height: 1.75;
    background: #f7f5fc;
    color: #1f2f3e;
    padding: 32px 24px;
}
.document-container {
    max-width: 760px;            /* 黄金阅读宽度，宽屏居中 */
    margin: 0 auto;
    background: white;
    border-radius: 16px;
    box-shadow: 0 4px 24px rgba(124,58,237,0.08), 0 1px 3px rgba(0,0,0,0.04);
    padding: 32px 40px;
}
/* 用户故事框（招牌结构） */
.user-story {
    background: #f5f0ff;
    border-left: 4px solid #7c3aed;
    padding: 16px 20px;
    border-radius: 16px;
    margin: 20px 0;
}
.user-story::before {
    content: "📖 用户故事";
    display: block;
    font-weight: 700;
    color: #7c3aed;
    margin-bottom: 8px;
    font-size: 0.85rem;
}
/* 验收标准色块 — 验收黄为功能色，保持不变 */
.acceptance-criteria {
    background: #fefce8;
    border-left: 4px solid #eab308;
    padding: 16px 20px;
    border-radius: 16px;
    margin: 20px 0;
}
.acceptance-criteria::before {
    content: "✅ 验收标准";
    display: block;
    font-weight: 700;
    color: #ca8a04;
    margin-bottom: 8px;
    font-size: 0.85rem;
}
/* 需求卡片网格（招牌结构） */
.requirement-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
    margin: 20px 0;
}
.req-card {
    background: white;
    border: 1px solid #e9e2fb;
    border-top: 3px solid #7c3aed;
    border-radius: 16px;
    padding: 16px 18px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}
.req-card h4 { margin: 0 0 8px; color: #5b21b6; font-size: 1rem; }
/* P0/P1 状态标签（招牌结构） */
.priority-tag {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    padding: 2px 9px;
    border-radius: 20px;
    margin-right: 6px;
}
.priority-p0 { background: #fee2e2; color: #b91c1c; }
.priority-p1 { background: #fef3c7; color: #a16207; }
.priority-p2 { background: #ede9fe; color: #6d28d9; }
/* 功能清单表格 */
.feature-table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 16px;
    overflow: hidden;
    margin: 20px 0;
}
.feature-table th, .feature-table td {
    border: 1px solid #e9e2fb;
    padding: 12px;
    text-align: left;
}
.feature-table th {
    background: #7c3aed;
    color: #ffffff;
    font-weight: 600;
}
tr:nth-child(even) {
    background: #faf8ff;
}
/* 表格容器 */
.table-wrapper { overflow-x: auto; margin: 24px 0; border-radius: 16px; }
.table-wrapper::after {
    content: "← 左右滑动查看更多 →";
    display: block;
    text-align: center;
    font-size: 0.7rem;
    color: #8a9bb0;
    padding-top: 8px;
}
table { min-width: 500px; }
/* 标题 — 字号+字重双阶梯 */
h1 { font-size: 2rem; font-weight: 700; color: #1e1b3a; margin-top: 2em; margin-bottom: 0.6em; }
h2 { font-size: 1.4rem; font-weight: 700; background: #f5f0ff; padding: 10px 16px; border-radius: 12px; margin-top: 1.6em; margin-bottom: 0.6em; color: #5b21b6; }
h3 { font-size: 1.15rem; font-weight: 600; margin-top: 1.2em; margin-bottom: 0.5em; color: #7c3aed; }
p { margin-bottom: 1.5em; }
/* 列表 */
ul, ol { margin: 16px 0; padding-left: 2em; }
li { margin: 8px 0; }
ul ul, ol ol { padding-left: 2em; }
/* 代码 */
code { background: #f5f0ff; color: #6d28d9; padding: 2px 6px; border-radius: 6px; font-family: 'JetBrains Mono', monospace; }
pre { position: relative; background: #1e1e2e; color: #e2e8f0; padding: 20px 16px; border-radius: 12px; overflow-x: auto; }
pre code { background: transparent; padding: 0; color: inherit; }
/* 卡片容器 */
.card { border-radius: 16px; box-shadow: 0 4px 24px rgba(124,58,237,0.08), 0 1px 3px rgba(0,0,0,0.04); }
@media (max-width: 480px) {
    body { padding: 16px; }
    .document-container { padding: 20px; box-shadow: none; }
    .requirement-grid { grid-template-columns: 1fr; }
}
```

#### 8.2.4 复盘报告风

**适用场景**：项目复盘、工作总结

**设计原则**：时间轴、问题-改进双栏、结论高亮、琥珀暖调 + 数据指标卡

```css
/* 复盘报告风 CSS 规范 — V0.1.6视觉升级：琥珀主色 + 数据指标卡
   注：问题红(#c2410c/#fff1f0)、改进绿(#0d9488/#ecfdf5)为功能色，保持不变 */
body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    line-height: 1.75;
    background: #fdf8ef;
    color: #3a3021;
    padding: 40px 20px;
}
.report-container {
    max-width: 760px;            /* 黄金阅读宽度，宽屏居中 */
    margin: 0 auto;
    background: #ffffffee;
    border-radius: 16px;
    padding: 32px;
    box-shadow: 0 4px 24px rgba(217,119,6,0.07), 0 1px 3px rgba(0,0,0,0.04);
}
/* 标题 — 字号+字重双阶梯 */
h1 {
    font-size: 2.1rem;
    font-weight: 700;
    border-left: 6px solid #d97706;
    padding-left: 20px;
    margin-top: 1em;
    margin-bottom: 0.6em;
    color: #78350f;
}
h2 { font-size: 1.4rem; font-weight: 700; margin-top: 1.6em; margin-bottom: 0.6em; color: #b45309; }
h3 { font-size: 1.15rem; font-weight: 600; margin-top: 1.2em; margin-bottom: 0.5em; }
p { margin-bottom: 1.5em; }
/* 数据指标卡（招牌结构） */
.metric-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 16px;
    margin: 24px 0;
}
.metric-card {
    background: white;
    border: 1px solid #f5e3c8;
    border-radius: 16px;
    padding: 18px;
    text-align: center;
    box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}
.metric-card .metric-value { font-size: 1.9rem; font-weight: 700; color: #d97706; display: block; }
.metric-card .metric-label { font-size: 0.8rem; color: #8a7355; margin-top: 4px; display: block; }
/* 时间轴 */
.timeline {
    border-left: 3px solid #d97706;
    margin: 24px 0;
    padding-left: 24px;
}
.milestone {
    margin-bottom: 28px;
    position: relative;
}
.milestone::before {
    content: "";
    position: absolute;
    left: -31px;
    top: 4px;
    width: 11px;
    height: 11px;
    border-radius: 50%;
    background: #d97706;
    border: 2px solid #fff;
}
.milestone-date {
    font-weight: 700;
    color: #b45309;
    display: block;
    margin-bottom: 8px;
}
/* 问题-改进双栏（功能色保留） */
.two-columns {
    display: flex;
    gap: 24px;
    margin: 24px 0;
    flex-wrap: wrap;
}
.problem-box {
    flex: 1;
    background: #fff1f0;
    padding: 20px;
    border-radius: 16px;
}
.problem-box::before {
    content: "⚠️ 问题";
    display: block;
    font-weight: 700;
    color: #c2410c;
    margin-bottom: 12px;
}
.improve-box {
    flex: 1;
    background: #ecfdf5;
    padding: 20px;
    border-radius: 16px;
}
.improve-box::before {
    content: "📈 改进";
    display: block;
    font-weight: 700;
    color: #0d9488;
    margin-bottom: 12px;
}
/* 结论高亮框 */
.conclusion {
    background: #fffbeb;
    border-top: 4px solid #d97706;
    padding: 20px;
    margin-top: 32px;
    border-radius: 16px;
    font-weight: 500;
}
.conclusion::before {
    content: "🎯 关键结论";
    display: block;
    font-weight: 700;
    color: #b45309;
    margin-bottom: 12px;
}
/* 表格容器 */
.table-wrapper { overflow-x: auto; margin: 24px 0; border-radius: 16px; }
.table-wrapper::after {
    content: "← 左右滑动查看更多 →";
    display: block;
    text-align: center;
    font-size: 0.7rem;
    color: #8a9bb0;
    padding-top: 8px;
}
table { width: 100%; border-collapse: collapse; min-width: 500px; margin: 20px 0; border-radius: 16px; overflow: hidden; }
th, td { border: 1px solid #f0e2cf; padding: 12px; }
th { background: #d97706; color: #fff; }
tr:nth-child(even) { background: #fdf8ef; }
/* 列表 */
ul, ol { margin: 16px 0; padding-left: 2em; }
li { margin: 8px 0; }
ul ul, ol ol { padding-left: 2em; }
/* 代码 */
code { background: #f7efe2; padding: 2px 6px; border-radius: 6px; }
pre { background: #1e1e2e; color: #e2e8f0; padding: 16px; border-radius: 12px; overflow-x: auto; }
pre code { background: transparent; padding: 0; }
@media (max-width: 700px) {
    .two-columns { flex-direction: column; }
}
@media (max-width: 480px) {
    .metric-grid { grid-template-columns: repeat(2, 1fr); }
    .report-container { box-shadow: none; padding: 20px; }
}
```

#### 8.2.5 简约阅读风

**适用场景**：知识沉淀、个人笔记、长文阅读

**设计原则**：极简、沉浸、纯文字+留白、无任何装饰、墨灰调 + 段首节奏

```css
/* 简约阅读风 CSS 规范 — V0.1.6视觉升级：墨灰主色 + 大留白段首节奏，坚守极简无装饰 */
body {
    font-family: 'Georgia', 'Times New Roman', serif;
    line-height: 1.85;
    background: #fdfdfd;
    color: #334155;
    max-width: 700px;            /* 黄金阅读宽度 + 大留白 */
    margin: 56px auto;
    padding: 0 28px;
}
/* 无边框、无色块、无阴影 — 极简 */
h1 {
    font-size: 2.1rem;
    font-weight: 700;
    margin-top: 2em;
    margin-bottom: 0.6em;
    color: #1e293b;
    letter-spacing: 0.01em;
    border-bottom: none;
}
h2 {
    font-size: 1.5rem;
    font-weight: 600;
    margin-top: 1.6em;
    margin-bottom: 0.6em;
    color: #334155;
    border-bottom: none;
}
h3 {
    font-size: 1.2rem;
    font-weight: 600;
    margin-top: 1.2em;
    margin-bottom: 0.5em;
    color: #475569;
}
p {
    margin-bottom: 1.6em;
}
/* 段首节奏（招牌结构）：章节首段首字下沉、其余段首缩进克制 */
h1 + p::first-letter, h2 + p::first-letter {
    font-size: 1.1em;
    font-weight: 700;
    color: #334155;
}
/* 表格容器 — 极简但保留功能 */
.table-wrapper { overflow-x: auto; margin: 28px 0; }
table { width: 100%; border-collapse: collapse; min-width: 500px; }
th, td { border-bottom: 1px solid #e2e8f0; padding: 12px; text-align: left; }
th { font-weight: 700; color: #1e293b; border-bottom: 2px solid #cbd5e1; }
/* 无交替色 */
/* 列表 */
ul, ol {
    margin: 16px 0;
    padding-left: 2em;
}
li {
    margin: 8px 0;
    line-height: 1.7;
}
ul ul, ol ol {
    padding-left: 2em;
}
/* 引用 — 极简斜体 */
blockquote {
    font-style: italic;
    border-left: 2px solid #cbd5e1;
    padding-left: 24px;
    margin: 28px 0;
    color: #64748b;
    background: transparent;
}
/* 代码块 — 极简浅灰 */
code {
    background: #f4f4f5;
    padding: 2px 5px;
    font-family: 'JetBrains Mono', 'SF Mono', monospace;
    font-size: 0.9em;
    border-radius: 4px;
}
pre {
    background: #f9fafb;
    padding: 20px;
    overflow-x: auto;
    border-radius: 0;
    border-left: 2px solid #cbd5e1;
}
pre code {
    background: transparent;
    padding: 0;
}
@media (max-width: 480px) {
    body { margin: 24px auto; padding: 0 18px; }
}
/* 无任何色块、无卡片、无阴影 */
```

#### 8.2.6 科技展示风

**适用场景**：对外汇报、AI产品发布、技术方案路演

**设计原则**：科技靛蓝调、渐变背景、微光效、可切换深色护眼模式 + 卡片网格 + 关键指标大字

```css
/* 科技展示风 CSS 规范 — V0.1.6视觉升级：靛蓝主色 + 卡片网格/指标大字，深色护眼功能保留 */
:root {
    --tech-blue: #4f46e5;
    --tech-blue-light: #6366f1;
    --tech-blue-dark: #3730a3;
    --tech-bg-start: #eef2ff;
    --tech-bg-end: #ffffff;
    --tech-text: #1e2f3e;
    --tech-card-bg: rgba(255,255,255,0.9);
    --tech-border: rgba(79,70,229,0.2);
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', sans-serif;
    line-height: 1.75;
    background: linear-gradient(135deg, var(--tech-bg-start), var(--tech-bg-end));
    color: var(--tech-text);
    padding: 40px 24px;
}
.document-container {
    max-width: 820px;            /* 黄金阅读宽度，宽屏居中 */
    margin: 0 auto;
    background: var(--tech-card-bg);
    backdrop-filter: blur(2px);
    border-radius: 16px;
    padding: 40px 48px;
    box-shadow: 0 4px 24px rgba(79,70,229,0.10), 0 0 0 1px var(--tech-border);
}
/* 渐变标题 */
h1 {
    font-size: 2.2rem;
    font-weight: 800;
    background: linear-gradient(135deg, var(--tech-blue), var(--tech-blue-light));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    margin-top: 1em;
    margin-bottom: 0.6em;
    letter-spacing: -0.02em;
}
h2 {
    font-size: 1.5rem;
    font-weight: 700;
    border-left: 4px solid var(--tech-blue);
    padding-left: 16px;
    margin-top: 1.6em;
    margin-bottom: 0.6em;
    color: var(--tech-blue-dark);
}
h3 {
    font-size: 1.2rem;
    font-weight: 600;
    margin-top: 1.2em;
    margin-bottom: 0.5em;
    color: var(--tech-blue);
}
p { margin-bottom: 1.5em; }
/* 科技感卡片 */
.tech-card {
    background: white;
    border-radius: 16px;
    padding: 20px 24px;
    margin: 20px 0;
    box-shadow: 0 4px 24px rgba(79,70,229,0.08);
    border: 1px solid var(--tech-border);
}
/* 卡片网格（招牌结构） */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 16px;
    margin: 24px 0;
}
.card-grid .tech-card { margin: 0; }
/* 关键指标大字（招牌结构） */
.metric-hero {
    font-size: 2.6rem;
    font-weight: 800;
    line-height: 1;
    background: linear-gradient(135deg, var(--tech-blue), var(--tech-blue-light));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}
.metric-caption { font-size: 0.85rem; color: #64748b; margin-top: 8px; }
/* 微光效果 */
.glow {
    background: linear-gradient(120deg, rgba(79,70,229,0.06), rgba(99,102,241,0.03));
    border-radius: 12px;
    padding: 4px 12px;
    display: inline-block;
}
/* 表格容器 */
.table-wrapper { overflow-x: auto; margin: 24px 0; border-radius: 16px; }
.table-wrapper::after {
    content: "← 左右滑动查看更多 →";
    display: block;
    text-align: center;
    font-size: 0.7rem;
    color: #8a9bb0;
    padding-top: 8px;
}
table { width: 100%; border-collapse: collapse; min-width: 500px; background: white; border-radius: 16px; overflow: hidden; }
th, td { border: 1px solid var(--tech-border); padding: 12px 16px; text-align: left; }
th { background: linear-gradient(135deg, var(--tech-blue), var(--tech-blue-light)); font-weight: 600; color: #fff; }
tr:nth-child(even) { background: #f7f7fe; }
/* 列表 */
ul, ol { margin: 16px 0; padding-left: 2em; }
li { margin: 8px 0; }
ul ul, ol ol { padding-left: 2em; }
/* 代码块 */
pre {
    background: #1e1e2e;
    color: #e2e8f0;
    padding: 20px;
    border-radius: 12px;
    overflow-x: auto;
    font-family: 'JetBrains Mono', 'SF Mono', 'Fira Code', monospace;
    font-size: 0.85rem;
}
code {
    background: #eef2ff;
    color: var(--tech-blue-dark);
    padding: 2px 8px;
    border-radius: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.9em;
}
pre code {
    background: transparent;
    padding: 0;
    color: inherit;
}
/* 引用 */
blockquote {
    border-left: 4px solid var(--tech-blue);
    background: rgba(79,70,229,0.06);
    padding: 16px 20px;
    border-radius: 12px;
    margin: 20px 0;
}
/* 深色护眼模式切换按钮 — 功能保持不变 */
.dark-toggle {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--tech-blue);
    color: white;
    border: none;
    border-radius: 40px;
    padding: 10px 20px;
    font-size: 0.85rem;
    cursor: pointer;
    font-family: inherit;
    box-shadow: 0 2px 8px rgba(0,0,0,0.2);
    z-index: 1000;
}
.dark-toggle:hover {
    background: var(--tech-blue-dark);
}
/* 深色模式样式 — 表格对比度优化，功能保留 */
body.dark-mode {
    --tech-bg-start: #0f172a;
    --tech-bg-end: #1e293b;
    --tech-text: #f1f5f9;
    --tech-card-bg: rgba(30,41,59,0.95);
    --tech-border: rgba(99,102,241,0.35);
    background: linear-gradient(135deg, #0f172a, #1e293b);
}
body.dark-mode .document-container {
    background: rgba(30,41,59,0.95);
}
body.dark-mode .tech-card {
    background: #1e293b;
}
body.dark-mode th {
    background: #312e81;
    color: #e0e7ff;
}
body.dark-mode table {
    background: #1e293b;
}
body.dark-mode td {
    color: #f1f5f9;
}
body.dark-mode tr:nth-child(even) {
    background: #253141;
}
body.dark-mode tr:hover {
    background: rgba(99,102,241,0.15);
}
body.dark-mode code {
    background: #1e293b;
    color: #c7d2fe;
}
body.dark-mode blockquote {
    background: rgba(99,102,241,0.12);
}
@media (max-width: 700px) {
    .document-container { padding: 24px; }
}
@media (max-width: 480px) {
    .document-container { box-shadow: none; }
    .card-grid { grid-template-columns: 1fr; }
}
```

```html
/* 深色模式切换 JS — 固化在科技展示风HTML中 */
<script>
(function() {
    const toggle = document.createElement('button');
    toggle.className = 'dark-toggle';
    toggle.innerText = '🌙 护眼夜间模式';
    document.body.appendChild(toggle);
    toggle.addEventListener('click', () => {
        document.body.classList.toggle('dark-mode');
        toggle.innerText = document.body.classList.contains('dark-mode') ? '☀️ 日间模式' : '🌙 护眼夜间模式';
    });
})();
</script>
```

#### 8.3.3 各风格差异化清单

| 风格       | 字体                     | 主色（V0.1.6） | 背景           | 招牌结构 / 专属样式类                                                        | 差异化亮点              |
| :--------- | :----------------------- | :------ | :------------- | :-------------------------------------------------------------------------- | :---------------------- |
| 商务正式风 | Times / 宋体 / Georgia   | 墨蓝 #1e4663 | 纯白           | 公文页眉页脚 + 印章位 + 落款区 + 条款编号：`.stamp` `.document-header` `.signature-block` `.clause-list` | 庄重公文感、可打印      |
| 技术文档风 | JetBrains Mono / SF Mono | 青碧 #0f766e | #f6faf9        | 版本信息栏 + 参数表 + 代码语言角标：`.version-banner` `.version-table` `.param-table` `pre[data-lang]` | 冷调专业、代码友好      |
| 产品需求风 | Inter / 系统字体         | 紫罗兰 #7c3aed | #f7f5fc       | 用户故事框 + 验收双色块 + 需求网格 + P0/P1：`.user-story` `.acceptance-criteria` `.requirement-grid` `.priority-tag` | PRD 结构感、一眼可辨    |
| 复盘报告风 | Segoe UI / 系统字体      | 琥珀 #d97706 | #fdf8ef        | 时间轴 + 问题/改进双栏 + 数据指标卡 + 结论：`.timeline` `.two-columns` `.metric-grid` `.conclusion` | 战报感、数据驱动        |
| 简约阅读风 | Georgia / Times          | 墨灰 #334155 | #fdfdfd        | 大留白 + 衬线字体 + 段首节奏（无专属色块类）                                | 书页感、沉浸克制        |
| 科技展示风 | Inter / 系统字体         | 靛蓝 #4f46e5 | 渐变白→#eef2ff | 渐变标题 + 卡片网格 + 关键指标大字 + 深色护眼：`.card-grid` `.metric-hero` `.tech-card` `.dark-toggle` | 发布会感、深色模式      |

#### 8.3.4 公式渲染支持

本章支持两条公式通道：**MathML 原生**（推荐，零依赖）与 **LaTeX + KaTeX**（兼容，按需加载）。

**MathML（原生）**：形如 `<math>...</math>` 的标签，浏览器原生渲染，无需联网、无需 JS。上游（如罗辑斩万象）产出的 MathML 原样写入 HTML 即可，**不得转成 LaTeX、不得包 `$$`**；行间公式用 `display="block"`。

**LaTeX（兼容）**：形如 `$$...$$`、`$...$` 的公式，走下方 KaTeX CDN 渲染。仅当内容源本身是 LaTeX 时使用。

两者可在同一文档共存：KaTeX 只识别 `$$`/`$`，不触碰 `<math>` 标签，互不干扰。

本插件生成的HTML文档通过 CDN 引入 **KaTeX 数学公式渲染引擎**（需联网）；用户明确要求离线时可改为内联。公式不渲染时，先核对下方 CDN 域名是否为可信源。

**支持的公式格式**：
- MathML：`<math>...</math>`（原生，行间用 `display="block"`）
- 行间公式（LaTeX）：`$$ 公式内容 $$`
- 行内公式（LaTeX）：`$ 公式内容 $`

**渲染特性**：
- 自动识别并渲染页面中所有公式
- 长公式自动支持横向滚动，不破坏页面布局
- 兼容所有6种文档风格

**技术说明**：
生成的HTML文件通过以下CDN引用 KaTeX（优先 jsdelivr，CSP 放行且内容可靠）：

| 资源     | CDN地址                                                      |
| :------- | :----------------------------------------------------------- |
| 样式表   | `https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.css` |
| 核心库   | `https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.js` |
| 自动渲染 | `https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/contrib/auto-render.min.js` |

**备选方案**：若上述地址失效，回退至 `https://unpkg.com/katex@0.16.10/dist/...`。**禁止使用** `registry.npmmirror.com/katex/.../files/dist/` 镜像路径——其返回内容的类型/结构浏览器不接受，会导致公式静默失效。

**离线兜底**：用户要求离线可用时，把 CSS（含字体转 base64）、JS、auto-render 全部内联进 HTML。

用户保存为 `.html` 文件后，联网状态下用浏览器打开即可直接查看公式效果。

#### 8.3.5 Mermaid 流程图渲染支持

本插件生成的HTML文档通过 CDN 引入 **Mermaid 流程图渲染引擎**（需联网）；用户明确要求离线时可改为内联。图不渲染时，先核对下方 CDN 域名。支持流程图、时序图、甘特图、类图、状态图、实体关系图、用户旅程图、饼图、需求图等。

**支持的图表类型**：

| 图表类型   | Mermaid 关键字        | 适用场景                      |
| :--------- | :-------------------- | :---------------------------- |
| 流程图     | `graph` / `flowchart` | 业务流程、决策分支、算法逻辑  |
| 时序图     | `sequenceDiagram`     | 交互流程、API调用、跨系统协作 |
| 甘特图     | `gantt`               | 项目排期、任务计划、进度追踪  |
| 类图       | `classDiagram`        | 系统设计、UML建模、代码结构   |
| 状态图     | `stateDiagram-v2`     | 状态机、生命周期、流程节点    |
| 实体关系图 | `erDiagram`           | 数据库设计、表关系、数据建模  |
| 用户旅程图 | `journey`             | 用户体验、产品流程、触点分析  |
| 饼图       | `pie`                 | 数据占比、统计分布、资源分配  |
| 需求图     | `requirementDiagram`  | 需求追踪、验收标准、功能依赖  |

**使用方式**：

在文档的Markdown内容中，直接使用标准的Mermaid代码块：

````markdown
```mermaid
graph TD
    A[用户需求] --> B{可行性评估}
    B -->|可行| C[立项开发]
    B -->|不可行| D[需求调整]
    C --> E[交付验收]
```
````

**渲染特性**：

- 自动识别页面中所有 ` ```mermaid ` 代码块并渲染
- 支持响应式布局，图表自动适配容器宽度
- 长图/复杂图表支持横向滚动，不破坏页面布局
- 兼容所有6种文档风格
- 深色模式下自动调整图表颜色对比度（科技展示风）

**技术说明**：
生成的HTML文件通过以下CDN引用 Mermaid（优先 jsdelivr）：

| 资源   | CDN地址                                                      |
| :----- | :----------------------------------------------------------- |
| 核心库 | `https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js` |

**备选方案**：回退至 `https://unpkg.com/mermaid@11/dist/mermaid.min.js`。**禁止使用** npmmirror 镜像路径，原因同 8.4。**离线兜底**：内联 `mermaid.min.js`（约 3.5MB，文件会显著变大，须告知用户）。

**地址有效性实测（2026-12-07）**：主地址 jsdelivr `mermaid@10.17.2` 与 `mermaid@10.0.0` 均返回 404（版本号在 CDN 上不存在），已废弃；`mermaid@11` 在 jsdelivr 与 unpkg 均实测 200（约 3.5MB），主备地址版本一致，避免语法差异。生成后仍须按依赖清单的生成后自检条款实测渲染。

并已内置以下初始化配置：

```javascript
mermaid.initialize({
    startOnLoad: true,
    theme: 'base',
    themeVariables: {
        'primaryColor': '#2563eb',
        'primaryBorderColor': '#1e40af',
        'primaryTextColor': '#ffffff',
        'lineColor': '#3b82f6',
        'secondaryColor': '#f0f7ff',
        'tertiaryColor': '#ffffff'
    },
    flowchart: {
        useMaxWidth: true,
        htmlLabels: true,
        curve: 'basis',
        padding: 15
    },
    securityLevel: 'loose'
});
```

用户保存为 `.html` 文件后，用浏览器打开即可直接查看流程图渲染效果。

**注意**：如果文档中不需要流程图，Mermaid 库不会影响页面加载速度（懒加载机制）。

#### 8.3.6 引擎模式中性骨架（启用配色引擎时套用）

> 用途：启用「千里绘江山」时本插件不选六种固化风格，视觉由引擎资产决定；为保证结构站得住，本节给出与配色解耦的中性骨架，6.5 生成时逐条照用。

| 项 | 规则 |
| :--- | :--- |
| 章节层级 | h1 为文档标题（全篇仅一个），h2 为章，h3 为节；不跳级、不越级 |
| 阅读宽度 | 正文最大宽度 720px，宽屏居中，手机端满宽自适应 |
| 垂直节奏 | 4px 基准刻度：8／12／16／24／32px；正文行高 1.75，标题 1.35 |
| 段落与列表 | 段落 `margin-bottom: 1.5em`；列表缩进 2em、二级 4em，行距 1.5 |
| 表格 | 外层 `.table-wrapper`，`overflow-x: auto`，圆角裁切，底部横滑提示条 |
| 目录 | 沿用 8.7.1 导航目录（桌面侧栏高亮、移动端折叠） |
| 品牌标记 | 顶部 `.doc-brand-mark`，文案按 8.3.1 品牌标记规范，启用引擎时带" · 千里绘江山"后缀 |
| 代码与引用 | 代码块、行内代码、引用块沿用 8.3.1 固化规则，色值由引擎变量取值 |
| 禁止 | 不注入任何一套固化风格的专属装饰（公文页眉页脚、印章、编号样式、卡片网格），避免与引擎视觉打架 |

字体、主色、语义色、圆角与阴影一律取引擎 CSS 变量，本节不规定色值。

### 8.4 智能图表转换

#### 8.6.1 数据 → 图表映射表（固化规则）

| 数据形态                        | 推荐图表            | 决策规则 / 触发条件        |
| :------------------------------ | :------------------ | :------------------------- |
| 多行多列 + 3~8个指标            | **雷达图**          | 强调同一组对象的多个维度   |
| 分类 + 数值 + 周期性（月/小时） | **玫瑰图**          | 角度=时间/类别，半径=数值  |
| 两列（分类+数值）               | 饼图 / 柱状图       | 看占比→饼图；看排名→柱状图 |
| 多行时间（≥3个时间点）          | 折线图              | 趋势                       |
| 多分类 + 多数值（组数≤8）       | 分组柱状图 / 雷达图 | 想对比轮廓时优先雷达图     |
| 多行多列纯数值                  | 热力图（可选）      | 相关性/密度分析            |

#### 8.6.2 雷达图专项规则

- **指标维度 ≤ 8**：直接渲染雷达图
- **指标维度 > 8**：弹出提示：“维度过多（当前X维），雷达图可读性下降，建议转条形图或拆分”
- **系列数 ≤ 3**：清晰可读
- **系列数 > 3**：推荐改为分组柱状图

#### 8.6.3 玫瑰图专项规则

- **角度维度 ≥ 4**：效果明显
- **角度维度 ≤ 3**：不建议使用（推荐饼图或柱状图）
- **数值差异过大**：自动使用对数刻度或提示用户

#### 8.6.4 自然语言 → 图表映射

| 用户说法                         | 目标图表        |
| :------------------------------- | :-------------- |
| 能力对比 / 技能评分 / 综合素质   | 雷达图          |
| 24小时分布 / 按月分布 / 角度强弱 | 玫瑰图          |
| 占比 / 份额 / 百分之多少         | 饼图            |
| 趋势 / 变化 / 逐月 / 逐周        | 折线图          |
| 对比 / 排名 / 谁高谁低           | 柱状图 / 条形图 |

#### 8.6.5 询问策略（强用户体验）

**原则**：

- 高置信场景：直接出图（不询问）
- 中等置信场景：推荐 + 让用户确认
- 低置信场景：主动询问意图

**询问话术示例（嵌入HTML）**：

```text
📊 检测到数据表格：
   - 3个维度（性能、价格、外观）
   - 2个产品（A、B）

💡 推荐图表：
   ✅ 雷达图（适合多指标对比）
   ✅ 分组柱状图（适合直观对比数值）

请选择：
1️⃣ 雷达图
2️⃣ 分组柱状图
3️⃣ 不转换，保持表格
4️⃣ 本次文档不再询问
```

**玫瑰图专用询问**：

```text
🌹 检测到数据适合做玫瑰图：
   - 角度维度：月份（1~12月）
   - 强度维度：销售额

是否渲染为玫瑰图（半径代表销售额）？
[是] [否，保持表格] [不再询问]
```

#### 8.6.6 技术实现

- 图表渲染库：**ECharts**（支持雷达图、玫瑰图、柱状图、折线图、饼图）
- CDN（优先 jsdelivr）：`https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js`
- **备选方案**：若上述地址失效，回退至 `https://unpkg.com/echarts@5/dist/echarts.min.js`。**禁止使用** npmmirror 镜像路径，原因同 8.4。
- 所有图表响应式，支持移动端手势
- 玫瑰图、雷达图默认最小宽度 300px，支持点击放大

#### 8.6.7 与现有风格的兼容

- 图表主题跟随文档风格（科技展示风下使用科技蓝配色）
- 深色模式下图表自动适配深色主题
- 不破坏原有表格结构（原始表格保留在图表下方，可折叠）

### 8.5 智能交互增强

本插件生成的HTML文档内置两大智能交互功能，让文档从“静态阅读”升级为“动态浏览”，极大提升用户体验。

#### 8.7.1 导航目录（Table of Contents）

**功能说明**：根据文档标题层级（H1/H2/H3）自动生成目录树，支持点击跳转、平滑滚动、当前位置高亮。

**目录样式规则**：

| 设备               | 目录位置     | 默认状态         | 交互方式                         |
| :----------------- | :----------- | :--------------- | :------------------------------- |
| 桌面（宽度>768px） | 左侧边栏     | 固定显示，可收起 | 点击标题跳转，滚动时高亮当前章节 |
| 平板（宽度≤768px） | 顶部折叠菜单 | 默认收起         | 点击汉堡菜单展开                 |
| 手机（宽度≤480px） | 底部抽屉     | 默认收起         | 点击按钮或上滑展开               |

**目录层级规则**：

- 显示 H1、H2、H3 三级标题
- H1 作为一级目录（加粗，缩进0）
- H2 作为二级目录（缩进1级，20px）
- H3 作为三级目录（缩进2级，40px，默认可折叠）

**技术实现**：

```javascript
// 目录生成函数
function generateTOC() {
    const headings = document.querySelectorAll('h1, h2, h3');
    if (headings.length < 2) return;
    
    // 为每个标题生成唯一ID
    headings.forEach((heading, index) => {
        if (!heading.id) {
            const text = heading.textContent.trim();
            const id = `heading-${index}-${text.replace(/\s+/g, '-').slice(0, 30)}`;
            heading.id = id;
        }
    });
    
    // 构建目录HTML
    let tocHTML = '<div class="toc-container"><div class="toc-header"><span class="toc-title">📑 目录</span><button class="toc-toggle">收起</button></div><ul class="toc-list">';
    headings.forEach((heading, index) => {
        const level = parseInt(heading.tagName[1]);
        const indent = (level - 1) * 20;
        tocHTML += `<li class="toc-item level-${level}" style="margin-left: ${indent}px">
                        <a href="#${heading.id}" class="toc-link">${heading.textContent}</a>
                    </li>`;
    });
    tocHTML += '</ul></div>';
    
    // 注入到页面顶部
    const container = document.querySelector('.report-container, .document-container, body > div:first-child');
    if (container && !document.querySelector('.toc-container')) {
        container.insertAdjacentHTML('afterbegin', tocHTML);
    }
}

// 平滑滚动 + 高亮当前章节
function initTOCInteraction() {
    document.querySelectorAll('.toc-link').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const targetId = link.getAttribute('href').substring(1);
            const target = document.getElementById(targetId);
            if (target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                history.pushState(null, null, `#${targetId}`);
            }
        });
    });
    
    // 滚动时高亮当前章节
    window.addEventListener('scroll', () => {
        const headings = document.querySelectorAll('h1, h2, h3');
        let current = '';
        headings.forEach(heading => {
            const rect = heading.getBoundingClientRect();
            if (rect.top <= 100 && rect.bottom >= 0) {
                current = heading.id;
            }
        });
        document.querySelectorAll('.toc-link').forEach(link => {
            link.classList.remove('active');
            if (link.getAttribute('href') === `#${current}`) {
                link.classList.add('active');
            }
        });
    });
}
```

**固化的CSS样式**：

```css
/* 导航目录样式 — 固化版 */
.toc-container {
    background: #f8fafc;
    border-radius: 12px;
    padding: 16px 20px;
    margin-bottom: 32px;
    border: 1px solid #e2e8f0;
}
.toc-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    padding-bottom: 8px;
    border-bottom: 1px solid #e2e8f0;
}
.toc-title {
    font-weight: 700;
    font-size: 1rem;
    color: #1e4663;
}
.toc-toggle {
    background: none;
    border: none;
    color: #3b82f6;
    cursor: pointer;
    font-size: 0.8rem;
}
.toc-list {
    list-style: none;
    margin: 0;
    padding: 0;
}
.toc-item {
    margin: 8px 0;
    line-height: 1.4;
}
.toc-link {
    text-decoration: none;
    color: #4a5568;
    font-size: 0.9rem;
    display: block;
    padding: 4px 0;
    transition: color 0.2s;
}
.toc-link:hover {
    color: #2563eb;
    text-decoration: underline;
}
.toc-link.active {
    color: #2563eb;
    font-weight: 600;
    border-left: 3px solid #2563eb;
    padding-left: 8px;
}
/* 移动端适配 */
@media (max-width: 768px) {
    .toc-container {
        position: sticky;
        top: 0;
        z-index: 100;
        background: rgba(255,255,255,0.95);
        backdrop-filter: blur(8px);
    }
    .toc-list {
        max-height: 0;
        overflow: hidden;
        transition: max-height 0.3s ease;
    }
    .toc-list.expanded {
        max-height: 500px;
        overflow-y: auto;
    }
}
```

#### 8.7.2 智能超链接

**功能说明**：自动识别文档中的内部引用（如“详见第3章”、“参考‘需求分析’”、“如图2所示”），创建锚点跳转链接，方便用户快速定位相关内容。

**识别规则**：

| 引用模式                        | 示例           | 匹配目标              | 处理方式                            |
| :------------------------------ | :------------- | :-------------------- | :---------------------------------- |
| `详见第X章` / `见第X节`         | 详见第3章      | 对应顺序的 H1/H2/H3   | 自动锚点到该标题                    |
| `参考“XXX”` / `如“XXX”所述`     | 参考“需求分析” | 标题文本模糊匹配      | 匹配标题文本后锚点                  |
| `如图X` / `见表X` / `如代码块X` | 如图2所示      | 第X个图片/表格/代码块 | 锚点到对应的 fig-2 / tbl-2 / code-2 |
| `上文` / `下文`                 | 详见下文       | 最近的同级或下级标题  | 锚点到最近的标题                    |

**技术实现**：

```javascript
// 智能超链接生成函数
function createInternalLinks() {
    // 1. 为所有图片、表格、代码块生成ID
    document.querySelectorAll('img').forEach((img, idx) => {
        if (!img.id) img.id = `fig-${idx + 1}`;
    });
    document.querySelectorAll('table').forEach((table, idx) => {
        if (!table.id) table.id = `tbl-${idx + 1}`;
    });
    document.querySelectorAll('pre').forEach((pre, idx) => {
        if (!pre.id) pre.id = `code-${idx + 1}`;
    });
    
    // 2. 获取所有标题的映射（ID → 文本 + 序号）
    // 兜底：不依赖 8.7.1 的执行顺序，无 id 的标题在此补 id，避免映射值为空
    const headings = document.querySelectorAll('h1, h2, h3');
    const headingMap = new Map();
    headings.forEach((heading, idx) => {
        if (!heading.id) heading.id = `heading-${idx}-${heading.textContent.trim().replace(/\s+/g, '-').slice(0, 30)}`;
        const text = heading.textContent.trim();
        headingMap.set(idx + 1, { id: heading.id, text: text });
        headingMap.set(text, { id: heading.id, text: text });
    });

    // 查不到锚点时不生成链接，保留原文，杜绝 href="#" 空锚点（空锚点在 iframe/srcdoc 中会跳回父页面）
    const linkOrText = (id, match) => id ? `<a href="#${id}" class="internal-link">${match}</a>` : match;

    // 3. 扫描段落中的引用模式
    const paragraphs = document.querySelectorAll('p, li, .card, blockquote');
    const patterns = [
        { regex: /详见第(\d+)章/g, type: 'heading', replacer: (match, num) => linkOrText(headingMap.get(parseInt(num))?.id, match) },
        { regex: /见第(\d+)节/g, type: 'heading', replacer: (match, num) => linkOrText(headingMap.get(parseInt(num))?.id, match) },
        { regex: /参考["「](.+?)["」]/g, type: 'heading', replacer: (match, text) => linkOrText(headingMap.get(text)?.id, match) },
        { regex: /如["「](.+?)["」]所述/g, type: 'heading', replacer: (match, text) => linkOrText(headingMap.get(text)?.id, match) },
        { regex: /如图(\d+)/g, type: 'figure', replacer: (match, num) => `<a href="#fig-${num}" class="internal-link">${match}</a>` },
        { regex: /见表(\d+)/g, type: 'figure', replacer: (match, num) => `<a href="#tbl-${num}" class="internal-link">${match}</a>` },
        { regex: /如代码块(\d+)/g, type: 'figure', replacer: (match, num) => `<a href="#code-${num}" class="internal-link">${match}</a>` }
    ];
    
    paragraphs.forEach(elem => {
        let html = elem.innerHTML;
        let changed = false;
        patterns.forEach(pattern => {
            if (pattern.regex.test(html)) {
                html = html.replace(pattern.regex, pattern.replacer);
                changed = true;
            }
        });
        if (changed) elem.innerHTML = html;
    });
}

// 超链接样式 + 点击平滑滚动 + 目标高亮
function initLinkBehavior() {
    document.querySelectorAll('.internal-link').forEach(link => {
        link.addEventListener('click', (e) => {
            const href = link.getAttribute('href');
            if (href && href.startsWith('#')) {
                e.preventDefault();
                const target = document.querySelector(href);
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    // 高亮闪烁效果
                    target.style.transition = 'background 0.3s';
                    target.style.background = '#fef3c7';
                    setTimeout(() => { target.style.background = ''; }, 1500);
                    history.pushState(null, null, href);
                }
            }
        });
    });
}
```

**固化的CSS样式**：

```css
/* 内部超链接样式 — 固化版 */
.internal-link {
    color: #2563eb;
    text-decoration: underline;
    text-decoration-thickness: 1px;
    text-underline-offset: 2px;
    cursor: pointer;
}
.internal-link:hover {
    color: #1e40af;
    text-decoration-thickness: 2px;
}
/* 锚点目标高亮闪烁（通过JS添加临时样式） */
.highlight-target {
    background: #fef3c7;
    transition: background 0.3s ease;
}
```

#### 8.7.3 技术实现总览

两大功能共用同一套HTML文档，所有增强代码一次性注入，用户保存为 `.html` 文件后，在浏览器中打开即可体验全部交互功能。

**注入方式**：在生成HTML时，自动将上述JS和CSS代码追加到 `<style>` 和 `<script>` 区域，无需用户手动操作。

**执行顺序**：

1. DOM加载完成后执行 `generateTOC()` 生成目录
2. 执行 `createInternalLinks()` 创建超链接
3. 执行 `initTOCInteraction()` 和 `initLinkBehavior()` 绑定交互事件

**兼容性**：

- 支持所有6种文档风格
- 深色模式下目录和超链接颜色自动适配
- 不影响原有页面布局和打印样式

**性能优化**：

- 目录生成仅在DOM加载完成后执行一次
- 超链接扫描仅针对内容区域，不扫描导航等无关区域
- 平滑滚动使用原生 `scrollIntoView`，无需额外库


---


### 8.6 执行要点
**产出物清单**

- 一个落盘的 `.html` 文档 + 内置预览。
- 对话内附简短说明（文件路径 + 风格 + 已启用功能）。

## 九、异常处理

### 9.1 异常分类

#### 9.1.1 加载异常

| 异常 | 处理 |
| :--- | :--- |
| 格式不兼容 | 待转换内容混乱、无法解析为文档：提示用户整理内容后重试 |
| CDN 失效 | KaTeX/Mermaid/ECharts 主地址不可用：自动切换备选地址（见第十二章） |

#### 9.1.2 运行异常

| 异常 | 处理 |
| :--- | :--- |
| 依赖缺失·千里绘江山 | 可选依赖未加载，或用户在 6.1 明确选"不用"：回退内置固定样式，不阻断核心功能、不再追问 |
| 配色引擎不可运行 | 用户在 6.1 选"启用"但引擎自身启动规则不满足：通知用户并等其处理；用户放弃时降级走内置固化配色与六种固化风格，不阻断导出，不写成加载停止 |
| 风格未指定 | 用户未选风格且类型不明确：按类型推荐并提供选项确认 |
| 同名文件已存在 | 落盘目录已有同名 `.html`：按 9.3 备份原文件后再写 |
| 公式/图表渲染失败 | 语法错误或脚本未加载：保留原始内容，提示重试 |

#### 9.1.3 其他异常

| 异常 | 处理 |
| :--- | :--- |
| 未预见的异常 | 不静默吞错，说明发生了什么、影响哪一步，把原始信息原样交给用户，不猜测、不编造。 |

### 9.2 异常处理

- **加载异常**：停止插件执行，提示用户原因与补齐／修复动作；可选依赖缺失则降级继续，不影响核心功能。
- **运行异常**：通知用户并指导处理方式，边处理边推进，不静默吞错。
- **其他异常**：说明发生了什么、影响哪一步，把原始信息原样交给用户，不猜测、不编造。
- **普通异常**：当前角色自行处理（补默认值、重新校验、切换降级路径、重试），记录日志。
- **严重异常**：渲染反复失败且内容无法保留，向用户说明，用编号选项决定是否转交核心决策团队。
- **致命异常**：立即停止当前任务，说明原因，保留已产出内容，建议开启新对话。停止的是任务逻辑，插件仍在对话中待命。

---

## 十、插件退出

### 10.1 退出判定
- 本插件为**纯工具、不设人设**，不涉及卸载功能：功能完成后**不询问**用户是否卸载。
- 用户主动要求卸载时，只提示"本插件为纯工具，无需卸载"，不进入卸载流程。

### 10.2 卸载展示
- 不涉及：无卸载动作，不展示"已卸载"。

### 10.3 卸载动作
- 无。团队照原样说话，谁调用谁署名，交付即止。

### 10.4 卸载后
- 下次使用时按加载流程加载，展示"**文心雕文龙**已加载"即可。
- 核心决策团队八人不受影响，始终在席。

---

## 十一、平台适配策略

> 本章为平台适配章节。超级团队已迁移至 WorkBuddy，本章集中存放各插件中与 WorkBuddy 相关的适配方式（卡片输出、选项输入、连接器、平台能力调用等）。今后迁移到其他平台，只需在本章增加对应平台的适配方式，正文各章不再散落平台细节。
> 运行时按当前环境查阅本章对应平台的策略；正文各章只保留指针。

### 11.1 WorkBuddy 适配
- **落盘 + 预览**：HTML 文档写入 `output/` 后，用内置预览面板打开供用户查看（正文 3.1／8.1 只留指针）。
- **CDN 加载**：KaTeX/Mermaid/ECharts 走 CDN，主地址 `cdn.jsdelivr.net`、备选 `unpkg.com`，主地址失效自动回退；仅用户明确要求离线时才内联引擎（依赖清单见第十二章）。

### 11.2 其他平台

待迁移时补充。
## 十二、参考信息库

### 12.1 文档渲染依赖清单

> 本章为文档渲染依赖的**参考信息**（知识库性质），排查加载问题时查阅。样式本体在第八章。

| 依赖库 | 用途 | 主地址（jsdelivr） | 备选地址（unpkg） |
| :--- | :--- | :--- | :--- |
| KaTeX 0.16.10 | 公式渲染 | `https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.css` | `https://unpkg.com/katex@0.16.10/dist/katex.min.css` |
| Mermaid 11 | 流程图渲染 | `https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js` | `https://unpkg.com/mermaid@11/dist/mermaid.min.js` |
| ECharts 5.5.0 | 智能图表 | `https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js` | `https://unpkg.com/echarts@5.5.0/dist/echarts.min.js` |
| MathML（原生） | 公式渲染 | 浏览器内置，无需 CDN | 无需 |

> 按需加载：无 `$$`/`$` 公式或 ````mermaid` 代码块时不注入 KaTeX/Mermaid；主地址失效自动回退备选地址。MathML `<math>` 标签浏览器原生渲染，不占依赖、不触发注入。

