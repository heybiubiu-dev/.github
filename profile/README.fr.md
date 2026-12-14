<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Outil de design sur canvas infini — concevez tout ce qui peut être conçu**

[Site](https://heybiubiu.dev) · [Dépôt](https://github.com/heybiubiu-dev/heybiubiu) · [Contact](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Français** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## Qu'est-ce que c'est

biubiu réunit l'IA et les humains sur un même canvas infini. Au sein d'un projet, les design tokens, la bibliothèque de composants et chaque livrable disposent de leur propre canvas, tout en partageant les mêmes tokens et définitions de composants.

La qualité d'un résultat ne se mesure ni au nombre de fonctionnalités ni à l'auto-évaluation d'un modèle : elle se mesure à la loi de qualité du design — jeux de référence par domaine, indicateurs JSON vérifiables automatiquement, et scores rubric d'un modèle visuel à version figée, captures à l'appui.

## Ce que vous pouvez concevoir

| Domaine | Livrable |
|---|---|
| Interface | UI App / Web et spécifications d'interaction |
| Présentation | Diaporamas |
| Graphisme | Affiches, visuels sociaux, marques et logos |
| Illustration | Illustration vectorielle et bitmap |
| Impression et packaging | Supports imprimés, design de packaging |
| Espace et plans | Plans d'intérieur et d'architecture |

## Dépôts

| Dépôt | Description |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Monorepo du produit (32 paquets de workspace) |

## Pile technique

- **Bureau** : Electron + React + moteur de canvas maison (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / administration** : UmiJS + Tailwind v4 + Ant Design Pro
- **Serveur** : Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Sans interface et intégrations** : `@biubiu/cli` (serveur MCP stdio `biubiu`)

## Marque

- Couleurs : noir encre `#0A0A0C` et lime `#CCFF00`
- Nommage : le produit s'écrit toujours `biubiu` — scope npm `@biubiu/*`, protocole `biubiu://`, répertoire de configuration `~/.biubiu/`, serveur MCP `biubiu`
- Les ressources d'icônes se trouvent dans [`assets/`](assets)

---

<sub>biubiu est une version de développement, pas encore publiée.</sub>
