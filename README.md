# fy-ui

飞扬工业风 UI（fy-ui）设计语言 skill —— 一套通用的工程化工业风视觉与交互规范，适用于 **Web 网站与个人作业**、**PPT / 演示文稿** 以及 **Flutter 应用**（原出自云上飞扬 App 与飞扬统一身份认证）。

## 简单来说

纸白或近黑的底上压 40px 方格，红只用来指出「这里可以点 / 这里是重点」，可点或核心的块缺两个对角，标题上面永远有一行拉宽的英文。

## 结构

```text
fy-ui/
├── SKILL.md                  入口：六条法则、载体与页面类型、部件速查、规则、交付清单
├── references/
│   ├── tokens.md             双主题色值、语义状态色、字体字号、密度断点、换色规范
│   ├── components.md         每个部件的 Flutter/CSS 对照、尺寸、语义、禁忌
│   ├── patterns.md           看板 / 阅读 / 流程三种范式，登录页、账号中心、空态与加载
│   ├── motion.md             三条曲线、时长表、编排、完整动效清单、减少动效
│   └── presentations.md      PPT / 演示文稿（16:9）与个人作业 / 纯静态网页专项指南
└── assets/
    ├── tokens.json           平台无关 token（颜色、字体、字号、间距、切角、动效）
    └── fy-ui.css             Web 套件：变量 + ef- 部件，无框架依赖
```

## 安装

这是一个标准 [Agent Skills](https://agentskills.io/) 包（根目录 `SKILL.md`），不绑定某一家 agent。

```bash
# 全局安装（任选其一）
git clone https://github.com/gkxqh/fy-ui.git ~/.trae-cn/skills/fy-ui   # Trae CN
git clone https://github.com/gkxqh/fy-ui.git ~/.claude/skills/fy-ui    # Claude Code
git clone https://github.com/gkxqh/fy-ui.git ~/.agents/skills/fy-ui    # OpenAI Codex
```

装好后重启 agent。直接说「按 fy 风格做这个页面 / PPT / 作业」，或点名 `fy-ui` 即可触发。

不支持 skills 的工具（只读 `AGENTS.md` / `.cursorrules` 的）：把仓库放进项目，在规则文件里加一行 ——

> 做界面或演示文稿时先读 `vendor/fy-ui/SKILL.md`，按里面的步骤和规则做，需要的文件都在同一目录。

## 覆盖范围

| 载体 | 起点 |
| --- | --- |
| **Web / 个人作业** | `assets/fy-ui.css` + `references/presentations.md` |
| **PPT / 演示文稿** | `references/presentations.md` + `assets/tokens.json` |
| **Flutter（App）** | `foc_app` 的 `lib/fy/` |

原生 iOS / Android、小程序、React Native 暂未提供现成组件库；需要时按 `assets/tokens.json` 的 token 自行落地。

## 相关仓库

- [gkxqh/foc_app](https://github.com/gkxqh/foc_app) — 云上飞扬客户端（Flutter），`lib/fy/` 是本设计语言的 Flutter 实现
- [gkxqh/fy_auth](https://github.com/gkxqh/fy_auth) — 飞扬统一身份认证与账号中心（`public/assets/fy-ui.css` 是本设计语言的 Web 实现）

## 说明

仓库内文字与代码为飞扬俱乐部自用，未附带开源许可证。
