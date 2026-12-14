<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Infinite-canvas design tool — design anything that can be designed**

[Website](https://heybiubiu.dev) · [Repository](https://github.com/heybiubiu-dev/heybiubiu) · [Contact](mailto:support@heybiubiu.dev)

<sub>**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## What it is

biubiu puts AI and people on the same infinite canvas. Inside one project the design tokens, the component library and every deliverable live on their own canvas while sharing one set of tokens and component definitions.

Whether a result is any good is not decided by feature counts or by a model grading itself — it is decided by the design quality law: per-domain benchmark sets, machine-checkable metric JSON, and pinned-version visual rubric scores with screenshots.

## What you can build

| Domain | Output |
|---|---|
| Interface design | App / Web UI and interaction specs |
| Presentations | Slide decks |
| Graphics | Posters, social visuals, brand marks and logos |
| Illustration | Vector and raster illustration |
| Print & packaging | Print collateral, packaging design |
| Space & drawings | Interior and architectural drawings |

## Repositories

| Repository | Description |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Product monorepo (32 workspace packages) |

## Tech stack

- **Desktop**: Electron + React + in-house canvas engine (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / admin**: UmiJS + Tailwind v4 + Ant Design Pro
- **Backend**: Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Headless & integrations**: `@biubiu/cli` (stdio MCP server `biubiu`)

## Brand

- Colors: ink black `#0A0A0C` with lime `#CCFF00`
- Naming: the product is written `biubiu` everywhere — npm scope `@biubiu/*`, custom protocol `biubiu://`, config directory `~/.biubiu/`, MCP server `biubiu`
- Icon assets live in [`assets/`](assets)

---

<sub>biubiu is a development build and has not been publicly released yet.</sub>
