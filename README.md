# fy-ui

飞扬工业风（Feiyang industrial）UI 设计语言 skill —— 给 AI 编码助手用的一套界面规则、token 和组件写法，覆盖 **Flutter**（云上飞扬 App）与 **Web**（飞扬统一身份认证 / 账号中心）。

骨架受 [endfield-ui-skill](https://github.com/hhikr/endfield-ui-skill) 启发，但强调色、切角、底纹、状态色四件已经迭代成飞扬自己的做法；差异和理由写在 [`references/origins.md`](references/origins.md)。

## 一句话

纸白或近黑的底上压 40px 方格，红只用来指出「这里可以点」，所有可点的块缺两个对角，标题上面永远有一行拉宽的英文，所有数字都是真的。

## 结构

```text
fy-ui/
├── SKILL.md                  入口：六条法则、页面类型、部件速查、做与不做、交付清单
├── references/
│   ├── origins.md            与 endfield-ui-skill 的差异和理由、两套实现的源流
│   ├── tokens.md             双主题色值、强调红用法、语义状态色、字体字号、密度断点
│   ├── components.md         每个部件的 Flutter/CSS 对照、尺寸、语义、禁忌
│   ├── patterns.md           看板 / 阅读 / 流程三种范式，登录页、账号中心、空态与加载
│   └── motion.md             三条曲线、19 档时长、完整动效清单、减少动效
└── assets/
    ├── tokens.json           平台无关 token（颜色、字体、字号、间距、切角、动效）
    └── fy-ui.css             Web 套件：变量 + ef- 部件，无框架依赖
```

Flutter 端组件不在这里：它们就是 `foc_app` 仓库的 `lib/fy/`（`fy.dart` 一把导出）。用在新项目时整目录复制过去，不要重写。

## 安装

这是一个标准 [Agent Skills](https://agentskills.io/) 包（根目录 `SKILL.md`），不绑定某一家 agent。

```bash
# 全局安装（任选其一）
git clone https://github.com/gkxqh/fy-ui.git ~/.trae-cn/skills/fy-ui   # Trae CN
git clone https://github.com/gkxqh/fy-ui.git ~/.claude/skills/fy-ui    # Claude Code
git clone https://github.com/gkxqh/fy-ui.git ~/.agents/skills/fy-ui    # OpenAI Codex
```

装好后重启 agent。直接说「按 fy 风格做这个页面」「云上飞扬风格」，或点名 `fy-ui` 即可触发。

不支持 skills 的工具（只读 `AGENTS.md` / `.cursorrules` 的）：把仓库放进项目，在规则文件里加一行 ——

> 做界面时先读 `vendor/fy-ui/SKILL.md`，按里面的步骤和规则做，需要的文件都在同一目录。

## 覆盖范围

| 平台 | 起点 |
| --- | --- |
| Flutter（App） | `foc_app` 的 `lib/fy/` |
| Web（IdP、账号中心、门户） | `assets/fy-ui.css` |

原生 iOS / Android、小程序、React Native 不在本仓库范围内；需要时按 `assets/tokens.json` 的 token 自行落地。

## 相关仓库

- [gkxqh/foc_app](https://github.com/gkxqh/foc_app) — 云上飞扬客户端（Flutter），`lib/fy/` 是这套设计语言的完整实现
- `gkxqh/fy_auth` — 飞扬统一身份认证与账号中心（`public/assets/fy-ui.css` 是 Web 端 token 源）
- [hhikr/endfield-ui-skill](https://github.com/hhikr/endfield-ui-skill) — 灵感来源

## 说明

仓库内文字与代码为四川大学飞扬俱乐部自用，未附带开源许可证。风格受《明日方舟：终末地》界面结构习惯启发，不包含任何游戏素材。

Powered By [四川大学飞扬俱乐部研发部](https://lab.feiyang.ac.cn/)
