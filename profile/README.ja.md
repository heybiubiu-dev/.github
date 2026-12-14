<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**無限キャンバス・デザインツール — デザインできるものは、なんでも**

[ウェブサイト](https://heybiubiu.dev) · [リポジトリ](https://github.com/heybiubiu-dev/heybiubiu) · [お問い合わせ](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## biubiu とは

biubiu は AI と人を同じ無限キャンバスに載せます。ひとつのプロジェクトの中で、デザイントークン、コンポーネントライブラリ、そして各成果物がそれぞれのキャンバスを持ちながら、同一のトークンとコンポーネント定義を共有します。

出来の良し悪しは機能数でもモデルの自己採点でも決めません。決めるのはデザイン品質律です — 領域ごとのベンチマークセット、機械検証できる指標 JSON、そしてバージョンを固定した視覚モデル rubric の生スコアとスクリーンショット。

## つくれるもの

| 領域 | 成果物 |
|---|---|
| インターフェース | App / Web の UI とインタラクション仕様 |
| プレゼン | スライド |
| グラフィック | ポスター、SNS 画像、ブランドマークとロゴ |
| イラスト | ベクター / ラスターイラスト |
| 印刷・パッケージ | 印刷物、パッケージデザイン |
| 空間・図面 | インテリア / 建築図面 |

## リポジトリ

| リポジトリ | 説明 |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | 製品モノレポ（32 のワークスペースパッケージ） |

## 技術スタック

- **デスクトップ**: Electron + React + 自社開発キャンバスエンジン（`@biubiu/canvas`、`@biubiu/canvas-skia`）
- **Web / 管理画面**: UmiJS + Tailwind v4 + Ant Design Pro
- **サーバー**: Hono + Zod OpenAPI、MySQL 8 + Prisma
- **ヘッドレス / 連携**: `@biubiu/cli`（stdio MCP サーバー `biubiu`）

## ブランド

- カラー：インクブラック `#0A0A0C` とライム `#CCFF00`
- 命名：製品名はすべて `biubiu` — npm スコープ `@biubiu/*`、独自プロトコル `biubiu://`、設定ディレクトリ `~/.biubiu/`、MCP サーバー `biubiu`
- アイコン素材は [`assets/`](assets)

---

<sub>biubiu は開発版で、まだ一般公開していません。</sub>
