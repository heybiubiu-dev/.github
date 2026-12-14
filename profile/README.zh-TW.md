<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**無限畫布設計工具 — 搞定任何可以設計的東西**

[官網](https://heybiubiu.dev) · [主要倉庫](https://github.com/heybiubiu-dev/heybiubiu) · [聯絡](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## 是什麼

biubiu 把 AI 與人放進同一張無限畫布：同一個專案裡，設計規範、元件庫與多件成品各自成畫布，彼此共用同一套 tokens 與元件定義。

「做得好不好」不看功能數量，也不看模型自評分，只看設計品質律的機檢結果——領域基準集 + 可機檢指標 JSON + 釘死版本的視覺模型 rubric 原始評分與截圖。

## 能做什麼

| 領域 | 產出 |
|---|---|
| 介面設計 | App / Web 介面與互動稿 |
| 簡報 | 投影片 |
| 平面 | 海報、社群圖、品牌與 Logo |
| 插畫 | 向量 / 點陣插畫 |
| 印刷與包裝 | 印刷品、包裝設計 |
| 空間與圖紙 | 室內 / 建築圖紙 |

## 倉庫

| 倉庫 | 說明 |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | 產品主要倉庫（Monorepo，32 個 workspace 套件） |

## 技術堆疊

- **桌面端**：Electron + React + 自研畫布引擎（`@biubiu/canvas`、`@biubiu/canvas-skia`）
- **Web / 管理台**：UmiJS + Tailwind v4 + Ant Design Pro
- **伺服端**：Hono + Zod OpenAPI，MySQL 8 + Prisma
- **無頭與整合**：`@biubiu/cli`（stdio MCP 伺服器 `biubiu`）

## 品牌

- 主色：墨黑 `#0A0A0C` + 螢光萊姆 `#CCFF00`
- 命名：產品名一律寫作 `biubiu`；npm 套件域 `@biubiu/*`、自訂協定 `biubiu://`、設定目錄 `~/.biubiu/`、MCP 伺服器 `biubiu`
- 圖示資產見 [`assets/`](assets)

---

<sub>biubiu 目前為開發版本，尚未正式上線。</sub>
