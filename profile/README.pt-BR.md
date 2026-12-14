<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Ferramenta de design em tela infinita — crie qualquer coisa que possa ser criada**

[Site](https://heybiubiu.dev) · [Repositório](https://github.com/heybiubiu-dev/heybiubiu) · [Contato](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · **Português (BR)** · [Čeština](README.cs.md) · [Bahasa Indonesia](README.id.md)</sub>

</div>

---

## O que é

biubiu coloca a IA e as pessoas na mesma tela infinita. Dentro de um projeto, os design tokens, a biblioteca de componentes e cada entrega ficam em sua própria tela, compartilhando o mesmo conjunto de tokens e definições de componentes.

A qualidade não é medida por quantidade de recursos nem pela autoavaliação de um modelo: ela é decidida pela lei de qualidade de design — conjuntos de referência por domínio, métricas em JSON verificáveis por máquina e notas de rubric de um modelo visual com versão fixa, com capturas de tela.

## O que dá para criar

| Domínio | Entrega |
|---|---|
| Design de interface | UI de App / Web e especificações de interação |
| Apresentações | Slides |
| Gráfico | Pôsteres, peças para redes sociais, marcas e logotipos |
| Ilustração | Ilustração vetorial e raster |
| Impressão e embalagem | Materiais impressos, design de embalagem |
| Espaço e pranchas | Plantas de interiores e de arquitetura |

## Repositórios

| Repositório | Descrição |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Monorepo do produto (32 pacotes de workspace) |

## Stack técnica

- **Desktop**: Electron + React + motor de canvas próprio (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / administração**: UmiJS + Tailwind v4 + Ant Design Pro
- **Servidor**: Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Headless e integrações**: `@biubiu/cli` (servidor MCP stdio `biubiu`)

## Marca

- Cores: preto tinta `#0A0A0C` e lima `#CCFF00`
- Nomenclatura: o produto é sempre escrito `biubiu` — escopo npm `@biubiu/*`, protocolo `biubiu://`, diretório de configuração `~/.biubiu/`, servidor MCP `biubiu`
- Os ícones estão em [`assets/`](assets)

---

<sub>biubiu é uma versão de desenvolvimento e ainda não foi lançado publicamente.</sub>
