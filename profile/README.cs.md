<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Nástroj pro design na nekonečném plátně — navrhněte cokoli, co jde navrhnout**

[Web](https://heybiubiu.dev) · [Repozitář](https://github.com/heybiubiu-dev/heybiubiu) · [Kontakt](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **Čeština** · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## Co to je

biubiu staví AI a lidi na stejné nekonečné plátno. V jednom projektu mají design tokens, knihovna komponent i každý výstup vlastní plátno, ale sdílejí jednu sadu tokenů a definic komponent.

Kvalitu neposuzuje počet funkcí ani sebehodnocení modelu — rozhoduje zákon kvality designu: oborové referenční sady, strojově ověřitelné metriky v JSON a skóre rubric vizuálního modelu s pevně danou verzí, včetně snímků obrazovky.

## Co lze vytvořit

| Oblast | Výstup |
|---|---|
| Design rozhraní | UI pro App / Web a specifikace interakcí |
| Prezentace | Snímky prezentace |
| Grafika | Plakáty, vizuály pro sociální sítě, značky a loga |
| Ilustrace | Vektorové i rastrové ilustrace |
| Tisk a obaly | Tiskoviny, design obalů |
| Prostor a výkresy | Interiérové a architektonické výkresy |

## Repozitáře

| Repozitář | Popis |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Monorepo produktu (32 balíčků workspace) |

## Technologický stack

- **Desktop**: Electron + React + vlastní plátnový engine (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / administrace**: UmiJS + Tailwind v4 + Ant Design Pro
- **Server**: Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Headless a integrace**: `@biubiu/cli` (stdio MCP server `biubiu`)

## Značka

- Barvy: inkoustová černá `#0A0A0C` a limetková `#CCFF00`
- Pojmenování: produkt se vždy píše `biubiu` — npm scope `@biubiu/*`, protokol `biubiu://`, konfigurační adresář `~/.biubiu/`, MCP server `biubiu`
- Ikonové podklady najdete v [`assets/`](assets)

---

<sub>biubiu je vývojová verze, zatím nebyla veřejně vydána.</sub>
