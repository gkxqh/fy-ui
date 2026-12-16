---
name: fy-ui
description: Build UI, web pages, personal project sites, dashboards, apps, and PPT/slide decks in the Feiyang industrial design language (fy-ui / 飞扬工业风). Off-white or near-black paper with a 40px grid, single accent red (#FF5340) for fill only, diagonal two-corner cuts on clickable/key blocks, wide uppercase Latin eyebrows over bold Chinese, tabular monospace numbers, 1px hairlines, semantic status colors, and crisp mechanical motion. Use when asked to design or style any screen, webpage, assignment, dashboard, Flutter app, or presentation in fy-ui style.
---

# 飞扬工业风 UI（fy-ui）

一套通用的工程化工业风设计语言，适用于 **Web 网页与个人作业**、**PPT / 演示文稿** 以及 **Flutter 应用**（原出自云上飞扬 `foc_app/lib/fy/` 与飞扬统一身份认证 `fy_auth`）。

## 一句话气质

像一份被工程化的技术运维手册：纸白或近黑的底上压 40px 方格，红只用来指出「这里可以点 / 这里是重点」，可点或核心的块缺两个对角，标题上面永远有一行拉宽的英文，所有数字都是真的。

这句话是给你的方向，不是界面文案，不要写进产品或作业正文里。

## 六条法则

1. **唯一强调色只做填充**。`#FF5340`（foc 红）只有三个含义：此处、可点、醒目。它从不当大面积底色，也**从不表示成功**（成功有 `ok` 绿）。
2. **切角 = 可点击 / 重点，而且是「对角两刀」**。可点或核心块右上、左下各切 9px；大块（头像、底部面板）左上切 22px。正文、图片、普通容器、代码块都是直角。看形状就能分出交互/重点和普通展示块。
3. **宽拉丁 + 粗中文**。Chakra Petch 全大写拉宽在上（`// WORKBENCH`），中文粗体在下（工作台）。编号、日期、计数用 IBM Plex Mono 等宽。
4. **真实数字做装饰**。`NO.01`、`2026.10.12`、`3 / 12`、`03 / 16` 就是工业感的来源，但每个都必须是真的。结构标注（步骤编号、序号）用标注黄 `#FFD800`，不用强调红。
5. **1px 细线分区 + 40px 方格**。用细线切空间，不用阴影、发光、渐变、圆角卡片。整个页面只在根部画一份方格底纹，内容容器背景不铺多余底色。
6. **短促机械动效**。三条曲线、明确时长与错开上限。每个动效对应一次操作；不弹跳、不缩放弹出、不循环装饰（PPT 与打印场景默认静止）。

## 第一步：选载体与页面类型

先确认载体：**Web 应用 / 个人作业**、**PPT 演示文稿** 还是 **Flutter App**，再选版式：

| 类型 | 用在 | 样子 |
| --- | --- | --- |
| **看板 / 展示**（大） | 工作台、总览、作业展示页、交互 Demo | 一行大数字（`FyStat` / `.ef-stat`，不打成卡片网格）→ 一行主操作按钮 → 左侧带强调边的面板。标题 24 号。 |
| **阅读 / 报告**（静） | 详情、Wiki、实验报告、论文网页、设置、列表 | 限宽 720 的一列，细线分区（`FySection` / `.ef-sec`）、键值行、代码块、图片配等宽图注。标题 20 号。 |
| **流程 / 表单**（紧） | 报修、接单、登录、提交表单 | 顶栏 + 步骤条 + 表单块 + 底部固定操作区。每屏只留一个红按钮。 |
| **PPT / 演示**（16:9） | 汇报幻灯片、答辩、技术分享 | 纸底 + 40px 方格母版，超大等宽章节编号，1px 细线分栏，图表灰底配红高亮。见 `references/presentations.md`。 |

拿不准就用阅读型：内容是给人读的。

## 第二步：取 token

- 平台无关的数值：`assets/tokens.json`（颜色、字体、字号、间距、切角、动效）。
- 为什么是这个值、对比度、双端同步与新项目换色规则：`references/tokens.md`。
- 两套主题：浅色纸 `#F4F4F2` + 墨 `#17181C`（适合阅读、作业报告、PPT 投影）；深色纸 `#0D0D0F` + 墨 `#F2F1EC`（适合暗场演示、账号中心、长时工作台）。深色是另一套完整取值，不是反色。

## 第三步：选平台落地

| 载体 | 起点 | 说明 |
| --- | --- | --- |
| **Web / 个人作业** | `assets/fy-ui.css` | 全部变量 + `ef-` 前缀部件，无框架依赖。单文件 HTML 作业可直接引入或内联其变量与核心类，详见 `references/presentations.md`。 |
| **PPT / 演示文稿** | `references/presentations.md` + `assets/tokens.json` | 16:9 字号阶梯、母版设置、五种高频页型与图表配色规范。 |
| **Flutter**（App） | `foc_app/lib/fy/`（`fy.dart` 一把导出） | 现成组件就是唯一实现：`FyPage`、`FyButton`、`FyPanel`、`FySection`、`FyPressRow`、`FyStat`…。新项目整目录复制过去，**不要重写组件**，缺什么按 `references/components.md` 补。 |

Flutter 端每个组件对应哪个 CSS 类、语义是否一致，见 `references/components.md` 的对照列。

## 部件速查

| 部件 | Flutter | Web | 意思 |
| --- | --- | --- | --- |
| 眉标 + 中文标题 | `FyPair` / `FyEyebrow` | `.ef-eyebrow` / `.ef-sec-title` | 分区、屏幕的名字，`//` 开头 |
| 字标 | `FyBrand` | `.brand` / `.brand-en` | 品牌/封面主标题位：英文 34 号 + 中文 18 号 |
| 按钮 | `FyButton`（primary / ghost / danger） | `.ef-btn` `.ghost` `.danger` | 可点；一组里只有一个红按钮 |
| 面板 | `FyPanel`（`accentEdge` / `cut`） | `.card` `.headrow` | 一块内容；左侧红边 = 当前这块 / 重点 |
| 分区 | `FySection` | `.ef-sec` | 上方细线 + 英文眉标 + 粗中文 |
| 键值行 | `FyKV` | `.ef-kv` | 字段名 / 值，下缘细线 |
| 可按行 | `FyPressRow` | `.ef-row` `.ac-item` | 按下左缘升起 3px 红条，内容右移 10 |
| 设置行 | `FyActionRow` | `.ef-kv` + `.switch-row` | 标签 + 右侧值 + `›` |
| 标签 | `FyTag`（`FyTone`） | `.ef-tag` | 状态：中性底灰、实心红、其余细线框 |
| 大数字 | `FyStat`（数字落定） | `.ef-stat` | 真实统计，标签用眉标 |
| 分段 / 标签栏 | `FySegmented` / `FyTabBar` | `.tabs` `.tab.on` | 当前项整格红块 + 切角 |
| 侧栏 | `FyRail` | `.ac-nav` `.ac-item.on` | 宽屏导航，左缘 3px 红边 |
| 开关 | `FySwitch` | `.switch-row input` | 44×24，打开为红 |
| 输入框 | `FyField` / `FySelect` | `.ef-input` | 直角细框；聚焦只留底部 2px 红线 |
| 提示条 | `FyNotice` | `.ef-msg`（单行） | 左缘 6px 色旗 + `!`；出错才用红 |
| 提示气泡 | `showFyToast` | — | 墨底 + 色旗，擦入 280 / 停 2s / 擦出 160 |
| 底部面板 | `showFySheet` | `.bindbox` | 顶缘斜线纹带 + 抓手，左上大切角 |
| 对话框 | `showFyConfirm` / `FyDialog` | `.crop-card` | 左缘 3px 红边，从上往下通电 |
| 空状态 | `FyEmpty` | `.fp-empty` | 斜线纹 + 一句完整的话 |
| 骨架 | `FySkeleton` | — | 静止斜线纹，不闪光 |
| 进度 | `FyProgress` | — | 24 格分段条，不转圈 |
| 步骤条 | `FySteps` | — | 方节点 + 细线，序号用标注黄 |
| 方格底纹 | `FyGround` | `body` 背景 | 全应用/母版一份，40px |
| 斜线纹 | `FyHatch` | — | 空态、处理中、面板顶带 |
| 主题切换 | `FyThemeToggle` + `fyRevealTheme` | `.ef-theme` + View Transitions | 从点击处扩散圆圈揭幕（Flutter Web 除外） |

## 规则

**颜色**
- 红只做填充，上面的字恒为 `on-accent`。浅色主题里红**当文字**必须换成 `#C0281A`（`accentInk`），深色用 `#FF5340`。
- **成功不是红**：`ok` 绿只给完成/正确态。状态全部走语义色（`info` 信息/待处理 / `work` 进行中 / `warn` 注意/待确认 / `ok` 完成 / `danger` 错误/关闭），见 `references/tokens.md`。
- 标注黄 `#FFD800`（浅色 `#8F7400`）只做结构标注，不做操作色。操作色只有红。
- 不用柔和投影、发光、装饰渐变。遮罩用 `scrim`。

**形状**
- 切角只给可点的东西或重点徽章（对角 9px）与大块容器（左上 22px）；切角里不压字，留白 ≥ 切角宽。
- 圆角一律 0，只有开关轨道和头像用圆形/胶囊。
- 页面背景透明，方格由根部/母版画；不要在页面里再铺一层底色。

**文字**
- 眉标是中文标题的**直译**（`// OVERVIEW` / 概览），不写 `SIGNAL`、`MODULE` 这类空洞风格词。想不出就用编号 `// 01`。
- 中文用系统黑体常规字重，正文行高 1.5；标签全大写、字距 .18em，中文不加字距。
- 数字用等宽 + tabular figures；日期写 `2026.10.12`。
- 界面或幻灯片上的字来自内容本身：不写比喻，不写本 skill 的内部叫法（眉标、切角、方格底纹…）。

**动效**（详见 `references/motion.md`）
- 出现 `snap`、快门/擦入/退出 `mech`、颜色变化 `ease`。回应操作 100–400ms，单个入场 ≤ 650ms，整段入场序列 ≤ 1s。
- 按压反馈是「擦入」不是「变亮」：按钮红底被墨色从左盖住，被盖住的文字同时反色。
- 不做持续循环装饰、不做弹簧果冻。
- 系统「减少动态效果」时全部归零，直接到终态（`Fy.d()` / Web `@media prefers-reduced-motion`）。

**触屏**
- 触控区 ≥ 44；触屏静态就是红底（没有 hover），hover 效果只给指针设备。
- 「当前在哪」用红块 + 加粗 + 记号（标签栏左上那段 20×3 墨线），不只靠颜色。

## 交付前清单

- [ ] 选了载体与页面类型，标题层级清晰统一。
- [ ] 未重写基础部件（Flutter 用 `lib/fy/`，Web 用 `fy-ui.css` 的现成类）。
- [ ] 红只出现在「此处 / 可点 / 醒目」上；没有红底大字，没有红表示成功。
- [ ] 状态与图表用的是 `info/work/warn/ok/danger`，不是彩虹渐变随手挑。
- [ ] 可点或重点块切了对角，切角没压字；其余图片、代码块、正文容器全是直角。
- [ ] 有眉标 + 中文成对；数字都是真实数据，日期格式统一。
- [ ] 浅色、深色都看过（或根据投影/打印场景选定浅色）；手机与桌面宽度都没有溢出。
- [ ] 减少动效打开后内容完整、无动画（PPT 仅用出现或擦入）。
- [ ] 输出内容里没有本 skill 的内部术语。

## 文件地图

| 文件 | 内容 |
| --- | --- |
| `assets/tokens.json` | 平台无关 token：颜色（双主题）、字体、字号、间距、切角、动效 |
| `assets/fy-ui.css` | Web 套件：变量 + `ef-` 部件（无框架依赖，可直接引） |
| `references/tokens.md` | 色值与对比、字体、字号、间距、密度断点、双端同步与新项目换色 |
| `references/components.md` | 每个部件的写法、Flutter/CSS 对照、语义与禁忌 |
| `references/patterns.md` | 看板 / 阅读 / 流程三种页面范式，登录页、账号中心、空态与加载 |
| `references/motion.md` | 曲线、时长表、编排、完整动效清单、属性约束与平台对应 |
| `references/presentations.md` | **PPT / 演示文稿母版与版式**、**个人作业 / 课程项目纯静态网页**指南 |
