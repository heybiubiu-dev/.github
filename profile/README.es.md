<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Herramienta de diseño en lienzo infinito — diseña todo lo que se pueda diseñar**

[Sitio web](https://heybiubiu.dev) · [Repositorio](https://github.com/heybiubiu-dev/heybiubiu) · [Contacto](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · **Español** · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## Qué es

biubiu pone a la IA y a las personas en el mismo lienzo infinito. Dentro de un proyecto, los design tokens, la biblioteca de componentes y cada entregable viven en su propio lienzo y comparten un único conjunto de tokens y definiciones de componentes.

La calidad no se mide por la cantidad de funciones ni por la autoevaluación de un modelo: se decide con la ley de calidad de diseño — conjuntos de referencia por dominio, métricas JSON verificables por máquina y puntuaciones rubric de un modelo visual con versión fija, con capturas.

## Qué puedes crear

| Dominio | Entregable |
|---|---|
| Diseño de interfaz | UI de App / Web y especificaciones de interacción |
| Presentaciones | Diapositivas |
| Gráfica | Carteles, piezas para redes, marcas y logotipos |
| Ilustración | Ilustración vectorial y de mapa de bits |
| Impresión y packaging | Piezas impresas, diseño de packaging |
| Espacio y planos | Planos de interior y de arquitectura |

## Repositorios

| Repositorio | Descripción |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Monorepo del producto (32 paquetes de workspace) |

## Stack técnico

- **Escritorio**: Electron + React + motor de lienzo propio (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / administración**: UmiJS + Tailwind v4 + Ant Design Pro
- **Servidor**: Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Headless e integraciones**: `@biubiu/cli` (servidor MCP stdio `biubiu`)

## Marca

- Colores: negro tinta `#0A0A0C` y lima `#CCFF00`
- Nomenclatura: el producto siempre se escribe `biubiu` — scope de npm `@biubiu/*`, protocolo `biubiu://`, directorio de configuración `~/.biubiu/`, servidor MCP `biubiu`
- Los recursos de iconos están en [`assets/`](assets)

---

<sub>biubiu es una versión de desarrollo y aún no se ha publicado.</sub>
