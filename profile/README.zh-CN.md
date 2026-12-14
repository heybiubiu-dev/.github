<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**无限画布设计工具 — 搞定任何可以设计的东西**

[官网](https://heybiubiu.dev) · [主仓库](https://github.com/heybiubiu-dev/heybiubiu) · [联系](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## 是什么

biubiu 把 AI 与人放进同一张无限画布：同一个项目里，设计规范、组件库和多件成品各自成画布，彼此共享同一套 tokens 与组件定义。

「做得好不好」不看功能数量，也不看模型自评分，只看设计质量律的机检结果——领域基准集 + 可机检指标 JSON + 钉死版本的视觉模型 rubric 原始评分与截图。

## 能做什么

| 领域 | 产出 |
|---|---|
| 界面设计 | App / Web 界面与交互稿 |
| 演示 | 幻灯片 |
| 平面 | 海报、社媒图、品牌与 Logo |
| 插画 | 矢量 / 位图插画 |
| 印刷与包装 | 印刷品、包装设计 |
| 空间与图纸 | 室内 / 建筑图纸 |

## 仓库

| 仓库 | 说明 |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | 产品主仓库（Monorepo，32 个 workspace 包） |

## 技术栈

- **桌面端**：Electron + React + 自研画布引擎（`@biubiu/canvas`、`@biubiu/canvas-skia`）
- **Web / 管理台**：UmiJS + Tailwind v4 + Ant Design Pro
- **服务端**：Hono + Zod OpenAPI，MySQL 8 + Prisma
- **无头与集成**：`@biubiu/cli`（stdio MCP 服务器 `biubiu`）

## 品牌

- 主色：墨黑 `#0A0A0C` + 荧光青柠 `#CCFF00`
- 命名：产品名统一写作 `biubiu`；npm 包域 `@biubiu/*`、自定义协议 `biubiu://`、配置目录 `~/.biubiu/`、MCP 服务器 `biubiu`
- 图标资产见 [`assets/`](assets)

---

<sub>biubiu 当前为开发版本，尚未正式上线。</sub>
