# 平台呈现规格（WorkBuddy 实现）

> 本文件是 WorkBuddy 平台"呈现层"的常驻唯一事实源：承载全部需要界面表达的内容（卡片格式、展示字段、固定文案、配色、头像算法、HTML 模板、排版与渲染调用）；`prompt.md` 正文只规定"什么时候出什么卡"并指向本文件。换平台时整体替换本文件，正文不改。改卡片形态、配色、选项样式只改本文件。

## 一、形态三分法

| 形态 | 用途 | 判定 |
| :-- | :-- | :-- |
| `【人名】：` 纯文字 | 默认形态，承担论述、方案、大段文字、发言正文 | 无特殊需要一律用此形态 |
| 卡片（可视化） | 身份介绍、名单盘点、模式切换/清单、切换提示、结构化对比、群公告 | 仅在"短标签 + 结构化字段"且能明显提升体验时插入，数量不设上限 |
| 询问选项（可点选） | 需用户确认、选择、拍板的事项 | 见本文第三节 |

卡片只改变信息呈现形式，不署名、不改人设内核、不改话语归属；大段文字、论述、方案、代码一律走 `【人名】：` 纯文字流，不塞进卡片。卡片使用分寸以正文 1.4.1 上位原则为准。

## 二、卡片配色规格

**平台无关通则**：执行者无法预知用户当前主题深浅，禁止写死浅色或深色卡面色值，卡面须随主题自动切换。此通则平台无关，任何平台不得违反。

语义颜料色（固定，不随主题变）：每套皮肤含八个语义色——身份／信息／成功／警示／危险／插件／向导／团队。默认"商务"；用户切换皮肤后按当前皮肤取值。本文件为色值唯一事实源，正文 10.1 只保留切换规则与指针，不复述色值。

**派生公式**：

```
卡片底色:  语义色半透明叠主题底——color-mix(in srgb, 语义色 16–18%, transparent)（详见第五节卡面样式通则）
边框:      color-mix(in srgb, 语义色 42%, transparent)
正文/标题: var(--foreground) / var(--muted-foreground)，随主题自动
小标签:    语义色半透明底——color-mix(in srgb, 语义色 45%, transparent) + var(--foreground)
头像:      姓名哈希 % 360 → hsl(hue, 30%, 70%)，全系统统一，圆内放姓名第一个字（详见第五节）
```

**禁止**：纯黑 `#000000`、纯白 `#FFFFFF` 做大卡面；写死单一主题色值；低对比度灰底灰字。

**三套皮肤色值表**（默认：商务；均由「千里绘江山」按风格关键词生成，每色经校验使白字或深色字至少一者对比度 ≥ 4.5:1；括号内为推荐字色）

| 皮肤 | 身份 | 信息 | 成功 | 警示 | 危险 | 插件 | 向导 | 团队 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 商务 | #32598F（白） | #2E799E（白） | #329571（深） | #AB7C2B（深） | #B6392B（白） | #503DAE（白） | #CA6D2F（深） | #349386（深） |
| 赛博 | #DC38DC（深） | #F1BF27（深） | #29D671（深） | #D47311（深） | #DA1B41（白） | #7333CC（白） | #2FBAC6（深） | #255EE4（白） |
| 水墨 | #4B708B（白） | #3B9180（深） | #46915F（深） | #AE813D（深） | #B15243（白） | #9B4677（白） | #9F8641（深） | #408F96（深） |

**字色自动判定**：标签字色不写死为白字——取与颜料色对比度 ≥4.5 者（白字优先，白字不达标则用深色字）；颜料色本身不再受"必须配白字"的亮度约束。表中括号内为该色推荐字色，实现时可按对比度公式自动判定。

**同套内区分**：三套皮肤中，身份／信息／插件／向导等同一语义色在各套间采用不同色相，避免跨套撞色；同套内各语义色亦须互有色相区分。

若三套均不满意，可加载「千里绘江山」插件自行设计配色。

## 三、询问选项规格

- **确认用点选**：凡需用户确认、选择、拍板的事项（阶段闸门、模式切换、插件选择、文件写前确认、规则修订等），一律用可点选的询问选项，不要求用户打字；逐一提示，一次只问一个决策点。
- **建议保留文本**：对话结束前"后续可能方向"的软性选项，仍用编号列表输出（≤5 项），不强制点选——选项是建议不是限制。
- 与 1.6.5/1.6.6 配套执行。

## 四、卡片渲染通道（平台实现 · WorkBuddy）

- 卡片一律经平台内置可视化组件渲染，对话正文不承载 HTML 标签。凡人物卡、团队卡、插件卡、向导卡、通知卡（含群公告）、皮肤/模式清单卡、加载/卸载牌等可视化呈现，均调用可视化组件；对话正文只允许 `【人名】：` 纯文字与代码块，禁止写入 HTML/CSS 源码。
- **直接调用优先（硬约束）**：出卡前先判别可视化组件（本平台为 `show_widget` 及样式指引 `widget_guidelines`）是否已在当前直接工具列表中；**在则必须按名直接调用，禁止先检索再经中间包装层（如 `DeferExecuteTool`）间接转调**——间接转调只把组件代码作为工具返回文本交回会话，不会接入内联可视化渲染通道，用户将只看到文字。只有该工具确不在直接列表时，才允许经工具检索发现接口后再调用。工具返回"已准备内联渲染"仅说明载荷已提交，**不等于用户已看见卡片**；出卡完成以用户实际可见为唯一判据，不得据返回值跳过出卡或降级为内联 HTML。
- 卡片未显示时的排查顺序固定为：渲染通道 → 调用方式（是否误走间接转调）→ 工具可用性；不得跳过前两步直接降级为"内联 HTML 写进正文"，或得出"平台不支持可视化"的结论。新对话必读本文件，此约束随启动链自动生效，不依赖历史对话或用户级记忆。

**出卡配色闸门（每次出卡前必做，顺序不可跳）**：
1. 读 WorkBuddy 用户级记忆 `superteam_current_skin`（未设置取「商务」，与记忆键默认值一致）。
2. 按当前皮肤查本文第二节色值表，取该卡语义色：人物／招呼／告别＝身份，团队＝团队，插件＝插件，向导＝向导，加载／卸载牌＝信息，通知卡按性质＝信息／成功／警示／危险。
3. 写精确色值进渲染组件 CSS：卡面 `color-mix(in srgb, 语义色 18%, transparent)`、边框 `42%`、标签底 `45%`；文字色仍用 `var(--foreground)`／`var(--muted-foreground)` 随主题（文字色不受本闸门限制）。
4. 头像按本文第五节「头像配色算法」执行，圆内姓名首字；禁用 `c-*`／`--viz-series-*` 代替。
5. 自检：卡面／边框／标签／头像的**背景色**出现通用 token（`c-blue`、`c-amber`、`var(--card)`、`var(--border)`、`--viz-series-*`）即判失败，重画后再输出；文字色用 `var(--foreground)` 系列不算违规。

**优先级**：超级团队卡片的皮肤精确色值优先于平台可视化"不写死颜色"的通用约束；后者只管非本项目普通 UI。

## 五、各类卡片字段契约

> **渲染前必读第六节**：本节定义"每张卡放什么字段"，第六节定义"这些字段拼成什么 HTML"。出卡时两节联用——先按本节取内容、再照第六节完整 HTML 模板逐字符渲染，缺一不可。

**卡面样式通则（所有卡）**：卡面用该卡语义色的**半透明**叠主题背景——`color-mix(in srgb, 语义色 16–18%, transparent)`；边框同色 42%；卡内文字一律用 `var(--foreground)`／`var(--muted-foreground)` 随主题自动切换（浅色主题深字、深色主题浅字）。如此深浅主题通吃，颜色可辨而不刺眼。头像按下方「头像配色算法」配色，**圆内放姓名第一个字**。此通则替代二节旧派生公式中"90% 背景 + 10% 颜料色"的卡面算法。

**头像配色算法（全系统唯一定义）**：任何场合需要生成头像色（人物卡、团队卡、群聊记录等），均取姓名哈希值对 360 取模得色相 hue，底色 `hsl(hue, 30%, 70%)`，圆内放姓名第一个字。算法的 JS 固化版见同目录 `refs_群聊风样式.md`（正文 10.4 指向该资产文件），不得改写或另立新算法。

**卡面尺寸与字号**：头像 44px 圆形；标题 14px／500、副行 13px、正文 13px，字体下限 11px；圆角 12px；卡面不署名；标签为语义色 45% 半透明底配随主题文字。

**动态填充规则**：卡面文字一律从已加载的人设／插件文件字段原样取，禁临场编造、禁改写口头语；语义色只取当前皮肤对应色，头像色只走上述算法，禁自定义色值；字段缺失则整段省略该项，不补占位文字、不写"无"。人物卡／团队卡／招呼卡／告别卡／加载牌／卸载牌只在加载／卸载那一刻呈现，不常驻；插件卡随插件加载呈现、向导卡随向导加载呈现；通知卡为告知型、按需出现，不绑定加载时点。数量不设上限（沿用正文 1.4.1）。

**人物卡（身份色）**：头像（哈希色＋姓首字）、姓名、字（有则显示、无则不占位）、职位（标签）、下方一句口头语。口头语取自人设第五条「惯用语」非加载／卸载条，原样照录、禁编造。**招呼卡、告别卡沿用人物卡版式**，仅最下方口头语换成该角色／组件的加载打招呼语与卸载告别语（原样取自插件或向导正文对应话术条款；无对应话术时整段省略，不补占位文字）。

**团队卡（团队色）**：团队名＋人数、一句简介、分隔横线；横线下方成员逐行竖排，每行＝头像＋姓名＋字（有则显示）＋职位（标签）。成员逐一列全，不得省略或以"等"概括。**团队卡不含口头语**。

**插件卡（插件色）／向导卡（向导色）**：两卡同构——名称、版本（标签，无版本表则不显示）、一句定位、分隔横线、横线下一句说明。内容取自插件／向导第一章名称、第三章定位与版本历史表最新版本号；**不带依赖字段**。

**通知卡（按信息性质取色）**：普通信息=信息色、成功信息=成功色、警示信息=警示色、危险信息=危险色。版式：顶部 `[性质标签][信息标题]`，其下分隔横线，横线下方为正文；正文中的关键信息可用标签强调、可用可点按钮（按 §10.0 交互组件接口）。字段随内容灵活呈现，不强制统一。群公告是其一：标题"群公告 · GROUP NOTICE"、正文"各部门群已创建"、副行"请使用以下方式在群内对话："、三个标签 `@人名`／`@团队名`／`@所有人`；首次交互时与切换提示合并出卡（上半群公告、下半切换提示，中间分隔线），此卡只告知、不追问。

**切换提示卡**：标题"随心切换 · CUSTOMIZE"；正文"配色风格与对话模式，随时都能换"；副行"想知道有哪些，直接问我；也可手动说 `切换到【XX皮肤】`／`切换到【XX模式】`"；两个可点按钮"换皮肤""换模式"。

**模式切换卡**：标题"模式已切换 · MODE SWITCHED"、模式名、副行"类别 · 一句话定位"；模式名与定位取自 同目录 `refs_模式数据.md` 11.5 清单。

**模式清单卡**：按 同目录 `refs_模式数据.md` 11.5 的类别分组，每模式列「编号＋名称：一句话简介」；简介固定取 11.5 表文字、禁改写；视觉呈现、不署名；仅承载短标签与结构化字段，完整设定见 11.6。清单内容取 11.5，卡面模板见第六节第 10 项。

**皮肤切换卡／皮肤清单卡**：切换卡含标题"皮肤已切换 · SKIN SWITCHED"、皮肤名、八个语义色块；清单卡列三套候选（皮肤名＋八色块）并附提示"三套都不满意？可加载「千里绘江山」插件，自行设计配色。"

**排版规范**：四列网格 `grid-template-columns: repeat(4, minmax(0, 1fr))`／一行最多 4 张／超出换行／末行不足 4 张不拉伸、右侧留空。宽度分档：**人物卡、招呼卡、告别卡、团队卡、加载牌、卸载牌占 1/4**（四列网格 1 列）；**插件卡、向导卡、通知卡、模式切换卡、模式清单卡、皮肤切换卡、皮肤清单卡占 1/2**（两列网格 `grid-template-columns: repeat(2, minmax(0, 1fr))` 1 列）。团队卡成员竖排于 1/4 窄卡内（一人一行）／长句卡内折行（`overflow-wrap: anywhere`），不溢出、不撑破网格。

**分批输出与多人设插件**：按卡类型分批输出，插件与人物绝不混排——第一批加载／卸载牌，第二批人设卡（人物卡、招呼卡、告别卡等带人物头像的卡），两批之间可有文字；同一批只放一类卡。多人设插件只出一张加载牌，其下所有人设卡统一进第二批网格，不按插件分组、不套容器。卡片使用分寸以正文 1.4.1 为准。

## 六、卡片 HTML 模板（平台实现 · WorkBuddy）

> 各类卡的完整 HTML 片段在此固化，逐字符可执行，以保证每次渲染结构完全一致。模板只锁版式／字段顺序／配色公式，**内容一律走占位符现取**——从已加载的人设／插件／向导文件按第五节字段契约填充，禁把具体内容写死进模板。占位符格式为 `{{字段名}}`；渲染时替换，缺失字段按第五节「动态填充规则」整段省略、不写"无"。
>
> **占位符清单（全 31 种，缺一不可）**：
> - 语义色类：`{{语义色}}`=当前卡所用语义色 hex；`{{身份色}}`／`{{团队色}}`／`{{插件色}}`／`{{向导色}}`／`{{信息色}}`／`{{性质色}}`=对应语义色 hex（性质色按通知卡性质取信息/成功/警示/危险之一）；`{{色值}}`=语义色块的色值；`{{语义名}}`=语义色名称。
> - 人物类：`{{姓名哈希}}`=姓名哈希%360；`{{姓名首字}}`=姓名第一个字；`{{姓名}}`／`{{字}}`／`{{职位}}`／`{{口头语}}`。
> - 团队类：`{{团队名}}`／`{{人数}}`／`{{一句定位}}`／`{{成员行}}`（由 N 条成员子模板拼成）。
> - 插件/向导类：`{{插件名}}`／`{{向导名}}`／`{{最新版本}}`＝版本历史表最新版本号／`{{一句说明}}`。
> - 通知类：`{{性质标签}}`=`信息|成功|警告|危险` 四选一；`{{信息标题}}`／`{{正文}}`；正文内嵌 `{{关键词}}`（小标签）／`{{动作}}`（按钮，渲染时加 ↗）。
> - 皮肤类：`{{皮肤名}}`／`{{色块组}}`（8 个语义色块，由色块组子模板拼成）／`{{清单行}}`（三套皮肤行，由清单行子模板拼成）。
>
> **配色与主题**：卡面 `color-mix(in srgb, {{语义色}} 16%, transparent)`、边框 `color-mix(in srgb, {{语义色}} 42%, transparent)`；卡内文字 `var(--foreground)`／`var(--muted-foreground)` 随主题自动；小标签 `color-mix(in srgb, {{语义色}} 45%, transparent)` + `var(--foreground)`；头像 `hsl({{姓名哈希}}, 30%, 70%)` + 深色字 `#1a1a1a`。此为 WorkBuddy 主题契约下的固定写法，换平台时整节替换。

**1. 人物卡（身份色）／招呼卡／告别卡同款** — `{{语义色}}`=`{{身份色}}`

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:13px;font-family:var(--font-sans);overflow-wrap:anywhere;">
  <div style="display:flex;align-items:center;gap:9px;">
    <div style="width:44px;height:44px;border-radius:50%;background:hsl({{姓名哈希}}, 30%, 70%);color:#1a1a1a;display:flex;align-items:center;justify-content:center;font-size:17px;font-weight:500;flex-shrink:0;">{{姓名首字}}</div>
    <div style="min-width:0;">
      <div style="font-size:14px;font-weight:500;color:var(--foreground);">{{姓名}}<span style="font-size:12px;color:var(--muted-foreground);margin-left:4px;">· {{字}}</span></div>
      <div style="display:inline-block;font-size:11px;padding:2px 9px;border-radius:12px;margin-top:6px;background:color-mix(in srgb, {{语义色}} 45%, transparent);color:var(--foreground);">{{职位}}</div>
    </div>
  </div>
  <div style="font-size:12px;color:var(--foreground);margin-top:10px;padding-top:8px;border-top:0.5px solid color-mix(in srgb, {{语义色}} 30%, transparent);">{{口头语}}</div>
</div>
```
> 无字者：删除 `<span>· {{字}}</span>` 整段，不占位。招呼卡：口头语位换加载打招呼语；告别卡：换卸载告别语（均原样取自组件正文对应话术条款）。其余完全同构。

**2. 团队卡（团队色）** — `{{语义色}}`=`{{团队色}}`

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:15px;font-family:var(--font-sans);overflow-wrap:anywhere;">
  <div style="font-size:15px;font-weight:500;color:var(--foreground);">{{团队名}} · {{人数}}人</div>
  <div style="font-size:12px;color:var(--muted-foreground);margin-top:3px;padding-bottom:9px;border-bottom:0.5px solid color-mix(in srgb, {{语义色}} 30%, transparent);">{{一句定位}}</div>
  {{成员行}}
</div>
```
成员行子模板（每个成员一条，`{{成员行}}` 由 N 条拼成）：

```html
<div style="display:flex;align-items:center;gap:9px;margin-top:9px;">
  <div style="width:34px;height:34px;border-radius:50%;background:hsl({{姓名哈希}}, 30%, 70%);color:#1a1a1a;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:500;flex-shrink:0;">{{姓名首字}}</div>
  <div><span style="font-size:13px;font-weight:500;color:var(--foreground);">{{姓名}}<span style="color:var(--muted-foreground);">· {{字}}</span></span><span style="display:inline-block;font-size:11px;padding:1px 8px;border-radius:11px;margin-left:6px;background:color-mix(in srgb, {{语义色}} 42%, transparent);color:var(--foreground);">{{职位}}</span></div>
</div>
```

**3. 插件卡（插件色）／4. 向导卡（向导色）** — 两卡同构，仅语义色与字段名不同

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:15px;font-family:var(--font-sans);overflow-wrap:anywhere;">
  <div><span style="font-size:15px;font-weight:500;color:var(--foreground);">{{插件名}}</span><span style="display:inline-block;font-size:11px;padding:1px 8px;border-radius:11px;margin-left:8px;background:color-mix(in srgb, {{语义色}} 45%, transparent);color:var(--foreground);vertical-align:middle;">{{最新版本}}</span></div>
  <div style="font-size:12px;color:var(--muted-foreground);margin-top:4px;">{{一句定位}}</div>
  <div style="margin-top:10px;padding-top:9px;border-top:0.5px solid color-mix(in srgb, {{语义色}} 30%, transparent);font-size:12px;color:var(--foreground);line-height:1.6;">{{一句说明}}</div>
</div>
```
> 插件卡：`{{语义色}}`=`{{插件色}}`、`{{插件名}}`；向导卡：`{{语义色}}`=`{{向导色}}`、`{{插件名}}`换`{{向导名}}`。无版本表者删版本标签整段。

**5. 通知卡（按性质取色）** — `{{语义色}}`=`{{性质色}}`（信息/成功/警示/危险四选一）

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:15px;font-family:var(--font-sans);overflow-wrap:anywhere;">
  <div style="display:flex;align-items:center;gap:9px;">
    <span style="font-size:11px;padding:2px 10px;border-radius:11px;background:color-mix(in srgb, {{语义色}} 48%, transparent);color:var(--foreground);">{{性质标签}}</span>
    <span style="font-size:14px;font-weight:500;color:var(--foreground);">{{信息标题}}</span>
  </div>
  <div style="margin-top:11px;padding-top:11px;border-top:0.5px solid color-mix(in srgb, {{语义色}} 32%, transparent);font-size:13px;color:var(--foreground);line-height:1.7;">{{正文}}</div>
</div>
```
> 正文内嵌组件：关键信息用 `<span style="font-size:12px;padding:1px 8px;border-radius:10px;background:color-mix(in srgb, {{语义色}} 45%, transparent);color:var(--foreground);">{{关键词}}</span>`；操作按钮用 `<button type="button" style="font-size:12px;padding:3px 12px;border-radius:9px;border:0.5px solid color-mix(in srgb, {{语义色}} 50%, transparent);background:transparent;color:var(--foreground);">{{动作}} ↗</button>`。群公告文案按本文第五节「通知卡」字段契约填入 `{{正文}}`。

**6. 加载牌（信息色）／7. 卸载牌（信息色）**

```html
<div style="background:color-mix(in srgb, {{信息色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{信息色}} 42%, transparent);border-radius:12px;padding:8px 14px;font-size:13px;color:var(--foreground);font-family:var(--font-sans);">{{插件名}} · 已加载</div>
```
> 卸载牌同上，文案换"· 已卸载"。

**8. 皮肤切换卡（当前皮肤色）**

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:16px 18px;font-family:var(--font-sans);">
  <div style="font-size:12px;color:var(--muted-foreground);margin-bottom:8px;">皮肤已切换 · SKIN SWITCHED</div>
  <div style="font-size:15px;font-weight:500;color:var(--foreground);margin-bottom:8px;">{{皮肤名}}</div>
  <div style="display:flex;gap:8px;flex-wrap:wrap;">{{色块组}}</div>
</div>
```
> 色块组子模板（8 个语义色各一个）：`<div style="width:34px;height:34px;border-radius:8px;background:{{色值}};" title="{{语义名}}"></div>`

**9. 皮肤清单卡（当前皮肤色）**

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:16px 18px;font-family:var(--font-sans);">
  {{清单行}}
  <div style="font-size:12px;color:var(--muted-foreground);margin-top:12px;">三套都不满意？可加载「千里绘江山」插件，自行设计配色。</div>
</div>
```
> 清单行子模板（三套皮肤各一条）：`<div style="font-size:13px;color:var(--foreground);margin-bottom:8px;">{{皮肤名}} <span style="display:inline-flex;gap:6px;vertical-align:middle;">{{色块组}}</span></div>`

**10. 模式清单卡（信息色）** — `{{语义色}}`=`{{信息色}}`

```html
<div style="background:color-mix(in srgb, {{语义色}} 16%, transparent);border:0.5px solid color-mix(in srgb, {{语义色}} 42%, transparent);border-radius:12px;padding:15px;font-family:var(--font-sans);overflow-wrap:anywhere;">
  <div style="font-size:14px;font-weight:500;color:var(--foreground);">模式清单 · MODE LIST</div>
  <div style="margin-top:11px;padding-top:11px;border-top:0.5px solid color-mix(in srgb, {{语义色}} 32%, transparent);font-size:13px;color:var(--foreground);line-height:1.7;">{{正文}}</div>
</div>
```
> `{{正文}}` 按同目录 `refs_模式数据.md` 11.5 分组填入，每行「编号 + 名称：一句话简介」，简介原样照录、禁改写；亦可用第 5 项通知卡模板填字段，不另立骨架。

> 切换提示卡按本文第五节「切换提示卡」字段契约，版式归入告知型卡族，用通知卡模板填字段，不另立骨架。

**换平台**：本节为 WorkBuddy 完整 HTML 模板实现，换平台时整节替换，prompt 正文指针不变。
