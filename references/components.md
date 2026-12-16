# 部件：写法、语义、禁忌

Flutter 端组件都在 `foc_app/lib/fy/`（`import 'package:foc_app/fy/fy.dart';` 一把导出）；Web 端类名在 `assets/fy-ui.css`。**先用现成的，不要重写**。缺的按本页末尾「推新部件」的规则补。

## 导航与框架

### 顶栏 `FyTopBar` / `.headrow`

英文眉标 + 粗中文标题，左对齐不居中，下缘一道细线，高度 64 起步（不是定值，大字号时让它变高而不是溢出）。

```dart
FyTopBar(en: 'WORKBENCH', title: '工作台', size: 24)
```

- 二级页用 `FyPage(en:, title:, body:, footer:)`：自带返回键（`canPop` 时）、系统栏样式、底部固定操作区。
- 顶栏不铺色，方格透上来。不要给它加背景色或阴影。

### 底部标签栏 `FyTabBar` / `.tabs`

面板底 + 上缘细线。当前项是**整格红块 + 切角**，左上角压一段 20×3 的墨色记号（不靠颜色单打独斗）。格内上行英文 9 号 `.14em`，下行中文 14 号。

- 始终有文字，不做纯图标标签。
- 切换时红块 280ms `mech` 滑过去，同时给一次 `HapticFeedback.selectionClick()`。
- Web 的 `.tabs` 是同一套写法的分段控件：`panel2` 底 + 1px 框 + 4px 内边距 + 34 高。

### 侧栏 `FyRail` / `.ac-nav`

232 宽，面板底 + 右缘细线。当前项 `panel2` 底 + 左缘 3px 红边，英文小标转 `accentInk`。窄屏（< 720）不要侧栏，换横向可滚动的页签，红边改到底部 3px。

## 按钮

### `FyButton` / `.ef-btn`

| 种类 | 静止 | 按下 / 悬停（Flutter） | 用在哪 |
| --- | --- | --- | --- |
| `primary` | 红底 `onAccent` 字 | 墨色从左擦入，被盖住那半的文字反色 | 一屏唯一的主要操作 |
| `ghost` | 透明 + 1px 细线框 | 墨 10% 底 + 文字转墨 | 次要操作、面板里的「全部 / 进入」 |
| `danger` | `dangerFill` 底 + 红字红框 | 红底 `onAccent` 字 | 删除、退出、强制关闭 |

- 高度 44（`large` 54，给登录页主按钮）；左右内边距 22（large 26）；字号 14（large 16），宽拉丁 600、`.08em`。
- 切角用 `FyCutBorder.click()`：右上 + 左下各 9。描边画在裁切边上、宽度取 2，裁掉外侧一半后视觉是 1px 内描边。
- 按下 100ms、松开/悬停 280ms，曲线 `mech`。**没有涟漪**（`NoSplash`）。
- `busy` 时铺 30% 斜线纹并停止响应，不转圈；禁用时整体 40% 不透明度。
- 一组按钮里只允许一个 `primary`。`FyIconButton` 是 44×44 的图标位，按下底变墨 10%，无外框。

Web 的 `.ef-btn` 采用轻量 CSS 实现（指针设备）：hover 转为墨 10%（`ghost`）或亮化反馈，active `primary` 切为墨底反色，`ghost`/`danger` 用 `inset box-shadow` 模拟 1px 框（配合 `clip-path` 切角）。触屏上不要依赖 hover。

### 筛选片 `FyChip`

32 高、左右 12、只切**右上 6**（比按钮小，因为块小）。选中红底 `onAccent`，未选中细线框 + `ink2` 字。用于校区、状态、标签筛选；横排可换行，不要做成下拉。

## 内容块

### 面板 `FyPanel` / `.card`

`panel` 底 + 四周 1px 细线。`accentEdge`：左缘 3px 红边，表示「当前这块」（工作台的主面板、对话框、提示条都用这条边）。`cut`：左上 22 大切角，给大块用（切角是「块」的语言，按钮的小切角是「点」的）。启用 `cut` 时，内部左上角留白必须 ≥ 22px（避免标题或内容压进切角）。

### 分区 `FySection` / `.ef-sec`

上缘细线 + 12 号英文眉标 + 15 号粗中文，标题下 14 间距，分区上下 18。页面里所有「一组设置」「一段信息」都用它，不要用卡片堆。

### 键值行 `FyKV` / `.ef-kv`

左字段名（14，`dim`）右值（14，`ink`，右对齐可断词），下缘细线，末行 `last: true` 去掉线。适合「账号、校区、加入时间」这类只读信息。

### 可按行 `FyPressRow` / `.ef-row`

细线分隔；按下（或 `current`）时左缘升起 3px 红条、整行内容右移 10，200ms `snap`。列表行、设置行、编号行共用这一个底座。

- `FyNumberedRow`：`NO.01` 宽 44 的等宽编号 + 标题 + 说明 + 右箭头。编号色 `dim`，`accentNo` 时转 `accentInk`。
- `FyActionRow`：设置项。标签 14/500 `ink2`，右侧 `meta` 等宽 13，末尾 `›`。窄屏或大字号时 `meta` 自动落到标题下方，避免主标签被挤断。

### 标签 `FyTag` / `.ef-tag`

等宽 11 号，上下 2、左右 10。三种形态：`FyTone.accent`（`.ef-tag.accent`）实心红；`neutral` 用 `panel2` 底（因为它常落在面板里，用页面底色会看不见）；其余语义色（`.info` / `.work` / `.warn` / `.ok` / `.danger`）是**细线框 + 同色字**。工单状态、活动状态、角色都走它。

### 大数字 `FyStat` / `.ef-stat`

等宽 30/600 tabular + 11 号大写标签，间距 2。`accent` 表示「这个数字不是零，要看一眼」，正常为 `ink`。打开时用 `FySettle` 落定一次（乱码 → 从左到右逐位锁定，600ms，只播一次）。

- 一排 2–4 个，间距 34，不打成等宽卡片网格。
- 数字必须真实；没有数据就显示 0 或空态，不要占位假数。

### 步骤条 `FySteps`

16px 方节点 + 1px 连线。已走：红底 + 对勾；当前：红底 + 6px 方点；未走：面板底 + 灰框。节点下是标注黄的 `01` 和两行内中文标签。异常流程（取消、强制关闭）停在末步时末节点转 `danger`。

## 表单

### 输入 `FyField` / `FyFieldBox` / `.ef-input`

外壳最小高 46（Web 为 44），直角细框。**聚焦时四周线框消失，只留底部 2px 红线**（替换而不是叠加，避免双层框）。label 在上（13，`dim`），helper 在下（12，`dim`），有 `error` 时用错误色替换 helper。

- 占位符用 `dim`；字号 15。
- `FySelect` 是同一外壳 + 下拉；`FySearchField` 左侧放大镜、有内容时右侧清空。

### 开关 `FySwitch` / `.switch-row input`

44×24 胶囊，滑块 18。关：`rule` 底 + 墨滑块；开：红底 + `onAccent` 滑块。120ms `snap`。

### 分段 `FySegmented`

`panel2` 底 + 1px 框 + 4 内边距 + 34 高。滑块是红块 + 切角，280ms `mech` 从旧位置推过去。当前项文字 `onAccent` 600，其余 `dim`。

## 反馈

### 提示条 `FyNotice`

左缘 6px 色旗 + 一个 `!` + 一句完整的话，从左擦入 280ms `mech`，不抖动。默认色是**强调红**（含义是「要看一下」），真出错才 `FyTone.danger`。可点时右侧出现「重试 / 查看须知」这类动作文字。

### 提示气泡 `showFyToast`

墨底 `ink` + 6px 色旗，文字 `paper`。擦入 280 → 停 2000 → 向右擦掉 160。同一时刻只留一条。位置默认让开底部标签栏（`bottomOffset: 88`）。

### 提示文字 `FyMsg` / `.ef-msg`

表单下一行 13 号：默认 `danger`，`ok: true` 时 `ok` 绿。

### 空状态 `FyEmpty`

细线框 + 45° 斜线纹（用细线色、55% 透明，只做质感），中间一块页面底色的小板承载文案（15/600 + 12 说明），下面可选一个操作或吉祥物。文案写成**一句完整的话**，说明这里将来会出现什么。

### 骨架 `FySkeleton`

一块静止斜线纹，不闪光、不渐变扫过。

### 进度 `FyProgress`

24 格分段条，格高 10、间隔 2。知道进度按格点亮；不知道进度时 6 格宽的一段从左走到右（1600ms）。

## 浮层

| 浮层 | 入口 | 形状与动效 |
| --- | --- | --- |
| 底部面板 | `showFySheet(en:, title:, children:)` | 左上 22 大切角；顶缘 18 高斜线纹带里放 40×4 墨色抓手；推入 360、推回 240，遮罩 200/160 |
| 确认框 | `showFyConfirm(...)` | 左缘 3px 红边，最大宽 380；从上往下通电 280、从下往上关 180；两按钮对半分 |
| 通用对话框 | `showFyDialog` / `FyDialog` | 同上，最大宽 440，正文最多占 60% 屏高后内部滚动 |
| 遮罩 | — | `scrim`，不模糊、不加发光 |

`danger: true` 只用于「删除 / 退出 / 强制关闭」这类不可逆操作，确认按钮才变 `FyButtonKind.danger`。

## 底纹与形状基元

- `FyGround`：40px 方格，挂在 `MaterialApp.builder` 最外层，1px 线半像素对齐。**全应用只有这一份**。
- `FyHatch`：45° 斜线（1.5px 线，默认 22% 墨）。用于空态、处理中、面板顶带、骨架。
- `FyCutBorder`：四角可各自指定切角，`FyCutBorder.click()` = 右上 + 左下。切角不超过短边一半。
- `FyFractionClipper`：按比例裁切，擦入类动效都用它。
- 主题揭幕 `fyRevealTheme(context, center, change)`：原生 Flutter 截旧界面 → 从点击处扩一个圆揭开新主题，460ms `easeOutCubic`（Flutter Web 因 `toImage` 不可靠直接切换）；纯 Web 端（`fy_auth`）使用 `document.startViewTransition` + `::view-transition-new(root)` 圆形裁切扩散（`240–600ms`，`mech`）。

## 徽章与身份

- `FyAvatar`：默认圆形 + 1px 细线；「我的」身份卡用 `square: true` 直角方框；无头像时显示首字（宽拉丁 700、`accentInk`），或 `logoFallback` 显示主题色 logo。
- `FyBrand`：眉标（可选）+ 34 号英文 + 18 号中文。窄屏用 `FittedBox` 缩放不换行。

## 推新部件

现成组件覆盖不到时，从固定规则推，不要发明风格：

1. 形状：可点 → 对角切 9（大块左上 22）；展示 → 直角。
2. 颜色：底色只从 `paper/panel/panel2`；线只从 `rule`；文字只从 `ink/ink2/dim/gray`；强调只做填充。
3. 文字：有标题就有眉标；有数字就等宽。
4. 动效：出现 `snap` + 60ms 错开（最多 4 项延迟），退出 `mech`，不弹跳。
5. 触控区 ≥ 44，语义标注（`Semantics(button/selected/toggled)`）齐全。

写完后先问一句：这个新部件会不会让人误以为「有切角但不可点」或「红了但不是操作」？会就改。
