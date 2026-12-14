---
name: fy-ui
description: Build screens and components in the Feiyang industrial design language (云上飞扬 / 飞扬工业风 / fy 设计系统) used by foc_app and fy_auth, on Flutter and web. Use when asked for a page, component, or restyle matching 云上飞扬, 飞扬账号, foc_app or account.feiyang.ac.cn. Do not use for unrelated visual styles or game-asset replication.
---

# 飞扬工业风 UI（fy-ui）

给飞扬自己的产品做界面时用这套规则：云上飞扬 App（Flutter，`lib/fy/`）与飞扬统一身份认证 / 账号中心（Web，`fy-ui.css`）。

这不是终末地风格的复制品。骨架借自 endfield-ui-skill，但有四处换成了自己的做法：**强调红、对角双切角、40px 方格底纹、语义状态色**。差异和理由见 `references/origins.md`——动手前先看那一页，否则会做出「像终末地但不对」的东西。

## 一句话气质

像一份被工程化的社团运维手册：纸白或近黑的底上压 40px 方格，红只用来指出「这里可以点」，所有可点的块缺两个对角，标题上面永远有一行拉宽的英文，所有数字都是真的。

这句话是给你的方向，不是界面文案，不要写进产品里。

## 六条法则

1. **唯一强调色只做填充**。`#FF5340`（foc 红）只有三个含义：此处、可点、醒目。它从不当大面积底色，也**从不表示成功**（成功有 `ok` 绿）。
2. **切角 = 可点击，而且是「对角两刀」**。可点的块右上、左下各切 9px；大块（头像、底部面板）左上切 22px。正文、图片、不可点的容器都是直角。看形状就能分出按钮和展示块。
3. **宽拉丁 + 粗中文**。Chakra Petch 全大写拉宽在上（`// WORKBENCH`），中文粗体在下（工作台）。编号、日期、计数用 IBM Plex Mono 等宽。
4. **真实数字做装饰**。`NO.01`、`2026.10.12`、`3 / 12`、`24 篇` 就是工业感的来源，但每个都必须是真的。结构标注（步骤编号、序号）用标注黄，不用强调红。
5. **1px 细线分区 + 40px 方格**。用细线切空间，不用阴影、发光、渐变、圆角卡片。整个应用只有根部画一份方格底纹，页面背景透明。
6. **短促机械动效**。三条曲线、19 档时长、三档错开。每个动效对应一次操作；不弹跳、不缩放弹出、不循环装饰。

## 第一步：选页面类型

| 类型 | 用在 | 样子 |
| --- | --- | --- |
| **看板**（大） | 工作台、总览、首页 | 一行大数字（`FyStat`，不打成卡片网格）→ 一行主操作按钮 → 左侧带强调边的面板。标题 24 号。 |
| **阅读**（静） | 详情、Wiki、条款、设置、列表 | 限宽 720 的一列，细线分区（`FySection`）、键值行、设置行。标题 20 号。 |
| **流程**（紧） | 报修、接单、大修接机、登录 | 顶栏 + 步骤条 + 表单块 + 底部固定操作区（`FyPage.footer`）。每屏只留一个红按钮。 |

拿不准就用阅读型：内容是给人读的。

## 第二步：取 token

- 平台无关的数值：`assets/tokens.json`（颜色、字体、字号、间距、切角、动效）。
- 为什么是这个值、对比度怎么算的：`references/tokens.md`。
- 两套主题：浅色纸 `#F4F4F2` + 墨 `#17181C`；深色纸 `#0D0D0F` + 墨 `#F2F1EC`。深色是另一套完整取值，不是反色。App 跟随系统 / 用户选择，Web 默认深色。

## 第三步：选平台落地

| 平台 | 起点 | 说明 |
| --- | --- | --- |
| **Flutter**（App） | `lib/fy/`（foc_app 仓库内，本机 `D:\foc_app\lib\fy`；`fy.dart` 一把导出） | 现成组件就是唯一实现：`FyPage`、`FyButton`、`FyPanel`、`FySection`、`FyPressRow`、`FyStat`…。新项目整目录复制过去。**不要重写组件**，缺什么按 `references/components.md` 补。 |
| **Web**（IdP、账号中心、门户） | `assets/fy-ui.css` | 全部变量 + `ef-` 前缀部件，无框架依赖。用 `class="ef-btn"` 这类现成类，不新造。 |

Flutter 端每个组件对应哪个 CSS 类、语义是否一致，见 `references/components.md` 的对照列。

## 部件速查

| 部件 | Flutter | Web | 意思 |
| --- | --- | --- | --- |
| 眉标 + 中文标题 | `FyPair` / `FyEyebrow` | `.ef-eyebrow` / `.ef-sec-title` | 分区、屏幕的名字，`//` 开头 |
| 字标 | `FyBrand` | `.brand` / `.brand-en` | 品牌位：英文 34 号 + 中文 18 号 |
| 按钮 | `FyButton`（primary / ghost / danger） | `.ef-btn` `.ghost` `.danger` | 可点；一组里只有一个红按钮 |
| 面板 | `FyPanel`（`accentEdge` / `cut`） | `.card` `.headrow` | 一块内容；左侧红边 = 当前这块 |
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
| 方格底纹 | `FyGround` | `body` 背景 | 全应用一份，40px |
| 斜线纹 | `FyHatch` | — | 空态、处理中、面板顶带 |
| 主题切换 | `FyThemeToggle` + `fyRevealTheme` | `.ef-theme` + View Transitions | 从点击处扩散圆圈揭幕 |

## 规则

**颜色**
- 红只做填充，上面的字恒为 `on-accent`。浅色主题里红**当文字**必须换成 `#C0281A`（`accentInk`），深色用 `#FF5340`。
- **成功不是红**：`ok` 绿只给完成态。工单状态全部走语义色（`info` 待分配 / `work` 维修中 / `warn` 等待确认 / `ok` 完成 / `danger` 关闭），见 `references/components.md`。
- 标注黄 `#FFD800`（浅色 `#8F7400`）只做结构标注，不做操作色。操作色只有红。
- 不用柔和投影、发光、装饰渐变。遮罩用 `scrim`。

**形状**
- 切角只给可点的东西；切角里不压字，留白 ≥ 切角宽。
- 圆角一律 0，只有开关轨道和头像用圆形/胶囊。
- 页面 `Scaffold` 背景透明，方格由根部画；不要在页面里再铺一层底色。

**文字**
- 眉标是中文标题的**直译**（`// TICKETS` / 工单），不写 `SIGNAL`、`MODULE` 这类风格词。想不出就用编号 `// 01`。
- 中文用系统黑体常规字重，正文行高 1.5；标签全大写、字距 .18em，中文不加字距。
- 数字用等宽 + tabular figures；日期写 `2026.10.12`。
- 界面上的字来自业务词汇：按钮写动作，标题写内容。不写比喻，不写本 skill 的内部叫法。

**动效**（详见 `references/motion.md`）
- 出现 `snap`、快门/擦入/退出 `mech`、颜色变化 `ease`。回应操作 100–400ms，单个入场 ≤ 650ms，整段入场序列 ≤ 1s。
- 按压反馈是「擦入」不是「变亮」：按钮红底被墨色从左盖住，被盖住的文字同时反色。
- 不做持续循环装饰、不做弹簧果冻。
- 系统「减少动态效果」时全部归零，直接到终态（`Fy.d()` / Web `@media prefers-reduced-motion`）。

**触屏**
- 触控区 ≥ 44；触屏静态就是红底（没有 hover），hover 效果只给指针设备。
- 「当前在哪」用红块 + 加粗 + 记号（标签栏左上那段 20×3 墨线），不只靠颜色。

## 交付前清单

- [ ] 选了页面类型，标题层级只有一种。
- [ ] 未重写组件：Flutter 用 `lib/fy/`，Web 用 `fy-ui.css` 的现成类。
- [ ] 红只出现在「此处 / 可点 / 醒目」上；没有红底大字，没有红表示成功。
- [ ] 状态用的是 `info/work/warn/ok/danger`，不是红黄绿随手挑。
- [ ] 可点的块切了对角，切角没压字；其余全是直角。
- [ ] 有眉标 + 中文成对；数字都是真实数据，日期格式统一。
- [ ] 浅色、深色都看过；360–430 宽和桌面宽度都没有溢出。
- [ ] 减少动效打开后内容完整、无动画。
- [ ] 界面文字里没有本 skill 的术语（眉标、切角、方格底纹…）。

## 文件地图

| 文件 | 内容 |
| --- | --- |
| `assets/tokens.json` | 平台无关 token：颜色（双主题）、字体、字号、间距、切角、动效 |
| `assets/fy-ui.css` | Web 套件：变量 + `ef-` 部件（取自 fy_auth，可直接引） |
| `references/tokens.md` | 色值与对比、字体、字号、间距、密度断点 |
| `references/components.md` | 每个部件的写法、Flutter/CSS 对照、语义与禁忌 |
| `references/patterns.md` | 看板 / 阅读 / 流程三种页面范式，登录页、账号中心、空态与加载 |
| `references/motion.md` | 曲线、时长表、编排、完整动效清单、平台对应 |
| `references/origins.md` | 和 endfield-ui-skill 的关系：借了什么、换了什么、为什么 |
