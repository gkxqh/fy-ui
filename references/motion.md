# 动效

三条主曲线、明确时长档位与错开上限。所有取值都在 `Fy`（`foc_app/lib/fy/fy_tokens.dart`）与 `assets/tokens.json` 里，不要临时改数值。

## 曲线

| 曲线 | 值 | 感觉 | 用在哪 |
| --- | --- | --- | --- |
| `snap` | `cubic-bezier(0.16, 1, 0.3, 1)` | 迅速到位后稳住 | 入场、列表行、开关、聚焦、按压回弹 |
| `mech` | `cubic-bezier(0.7, 0, 0.2, 1)` | 慢起、硬停 | 快门、擦入、推入、通电、按钮完成穿过、所有退出 |
| `ease` | `cubic-bezier(0.2, 0.7, 0.1, 1)` | 均匀 | 颜色变化、通用平滑过渡 |

退出用翻转的 `mech`（`Fy.mech.flipped`）：慢慢松开再关上，感觉像机械件回位，不是简单反向播放。原生 Flutter 的主题揭幕（`fyRevealTheme`）单独使用 `easeOutCubic`（460ms）扩散圆孔。

## 时长

| 名字 | ms | 用在哪 |
| --- | --- | --- |
| `press` | 100 | 按钮按下、芯片选中、输入框聚焦 |
| `switch` | 120 | 开关轨道变色与滑块位移动效 |
| `come` | 160 | 分块入场（水平擦入 + 12px 位移 + 淡入） |
| `scrimOut` / `toastOut` | 160 | 遮罩退出 / 提示气泡退出 |
| `dialogOut` | 180 | 对话框关上 |
| `row` / `scrimIn` | 200 | 列表行色条与位移 / 遮罩进入 |
| `sheetOut` | 240 | 底部面板推回 |
| `drive` | 260 | 擦入（只裁切，不位移不淡入） |
| `wipe` / `dialogIn` / `toastIn` | 280 | 按钮擦入、标签栏滑块、提示条擦入、对话框通电、提示气泡进入 |
| `comeRow` | 320 | 列表换内容时逐行亮起（8px 位移 + 淡入） |
| `shutter` | 360 | 换页快门（返场 / Web 同源转场） |
| `sheetIn` | 360 | 底部面板推入 |
| `fill` | 450 | 填充类反馈 |
| `themeReveal` | 460 | 深浅揭幕圆圈（仅原生端） |
| `shutterIn` | 500 | 换页快门（Flutter push 进场，展开 `mech` 慢起段） |
| `power` | 520 | 看板通电（垂直裁切展开） |
| `settle` | 600 | 大数字落定、按钮完成穿过反馈 |
| `progressIndeterminate` | 1600 | 未知进度分段条循环扫过 |
| `toastHold` | 2000 | 提示气泡停留 |

## 错开间隔与上限

| 间隔 | ms | 上限 | 用在 |
| --- | --- | --- | --- |
| `staggerRow` | 38 | 最多 8 项 | 列表逐行亮起（`FyCome`） |
| `staggerBlock` | 40 | 最多 8 项 | 看板通电（`FyPower`） |
| `staggerSegment` | 45 | 最多 8 项 | 分段结构依次组装 |
| `comeStep` | 60 | 最多 4 项延迟（前 5 块，max 240ms） | 页面分块入场（`FyIn` / `.ef-in > *`） |

整段入场序列总时长必须控制在 **1 秒以内**；超过上限的后续项不再继续递增延迟。

## 动画属性约束

- 只动画合成层属性：`transform`、`opacity`、`clip-path`（Flutter 对应 `ClipRect` / `ClipPath`）、`background-color`。
- 禁止动画 `width`、`height`、`margin`、`padding`、`left/top` 等触发布局重排的属性。

## 清单

### 打开页面

| 动效 | 触发 | 时长 | 曲线 | 实现 |
| --- | --- | --- | --- | --- |
| 分块入场 | 页面首次构建 | 160 + 60×min(n, 4) | snap | `FyIn(index:)` / `.ef-in > *`，左擦入 12px + 淡入 |
| 看板通电 | 面板首次出现 | 520 + 40×min(n, 8) | mech | `FyPower(index:)`，垂直裁切展开 + 淡入，无位移 |
| 逐行亮起 | 列表内容切换 | 320 + 38×min(n, 8) | snap | `FyCome(index:)`，左擦入 8px + 淡入 |
| 大数字落定 | 数字首次出现 | 600 | 线性进度 | `FySettle`：乱码 → 从左到右逐位锁定，只播一次 |
| 换页快门 | push / pop 页面 | 进 500 / 退 360 | mech | `FyPageRoute` / `FyShutterTransitionsBuilder`，斜边 18px 随门落直，门沿 3px 红线淡出 |
| 底部面板 | `showFySheet` | 360 / 240 | mech | 从下推入，遮罩 200 / 160 |
| 对话框 | `showFyConfirm` | 280 / 180 | mech | 从上往下通电（垂直裁切） |

iOS / macOS 不换快门，保留系统转场（否则会丢侧滑返回手势）。

### 回应操作

| 动效 | 触发 | 时长 | 曲线 | 实现 |
| --- | --- | --- | --- | --- |
| 按钮擦入 | 按下 100 / 悬停松开 280 | mech | 墨色从左侧盖住红底，被盖住的文字反向裁切后反色叠上 |
| 行色条落下 | 按下或当前 | 200 | snap | 左缘 3px 红条由 0 长到整行高，内容右移 10 |
| 滑块移动 | 切换分段 / 标签 | 280 | mech | `FySlidingSelector`，红块带切角滑到新格 |
| 开关 | 切换 | 120 | snap | 轨道变色 + 滑块 3→23 |
| 聚焦 | 输入框获得焦点 | 100 | snap | 四周线框消失，只留底部 2px 红线 |
| 进度 | 知道 / 不知道进度 | 1600 循环 | 线性 | 24 格：按格点亮 / 6 格一段扫过 |

### 进出与状态

| 动效 | 时长 | 曲线 | 说明 |
| --- | --- | --- | --- |
| 提示条擦入 | 280 | mech | 从左露出（`FyDrive`），不抖动、不位移 |
| 提示气泡 | 280 → 2000 → 160 | mech | 擦入、停留、向右擦掉；同时只留一条 |
| 按钮处理中 | — | — | 铺 30% 斜线纹 + 停止响应，不转圈 |
| 完成反馈 | 600（`settle`） | mech | 强调色在按钮里从左到右穿过一次（`doneTick`，`danger` 按钮不播） |
| 深浅揭幕 | 原生 460 / Web 240–600 | 原生 `easeOutCubic` / Web `mech` | 原生截旧界面挖圆扩散（Flutter Web 直接切换）；纯 Web 走 View Transitions `circle()` 扩散 |

## 禁止

- 不做持续循环的装饰动画（呼吸、扫描线、粒子、光晕）。
- 不做弹簧、果冻、回弹、缩放弹出。
- 不用淡入淡出做主要转场（本风格用「擦」「推」「通电」这类带方向的动效）。
- 不在滚动时做视差或模糊头部。
- 出错不要抖动；用提示条擦入 + 一句完整的话。

## 减少动效

系统打开「减少动态效果」时，所有时长归零、直接到终态，内容必须完整可读：

- Flutter：所有组件走 `Fy.d(context, duration)`，路由走 `Fy.reduceMotion`。
- Web：`@media (prefers-reduced-motion: reduce)` 关掉 `ef-in` / `ef-drive` / 交互 `transition`。
- 新写的动效如果绕过了这两个入口，等于这个开关失效——不要绕过。

## Web 对应

`assets/fy-ui.css` 内置了 `--motion`（`snap`）、`--mech`、`--ease` 三个曲线变量，以及 `ef-come`（160ms，`translateX(-12px)` + 淡入）和 `ef-drive`（260ms，`clip-path: inset(0 100% 0 0)` → `inset(0 -4% 0 0)`）两个关键帧。用 `.ef-in > *` 做 60ms 阶梯入场（前 5 块），用 `.ef-drive` 做单块擦入。Web 端交互动画（按钮背景色切换、输入框底线聚焦、开关滑块）使用原生 CSS `transition` 配合 `--mech` / `--motion` 实现，不引入外部动画库。
