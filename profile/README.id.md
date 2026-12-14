<div align="center">

<img src="assets/avatar-1024.png" width="128" alt="biubiu" />

# biubiu

**Alat desain kanvas tak terbatas — rancang apa pun yang bisa dirancang**

[Situs](https://heybiubiu.dev) · [Repositori](https://github.com/heybiubiu-dev/heybiubiu) · [Kontak](mailto:support@heybiubiu.dev)

<sub>[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [Čeština](README.cs.md) · **Bahasa Indonesia**</sub>

</div>

---

## Apa ini

biubiu menempatkan AI dan manusia di kanvas tak terbatas yang sama. Dalam satu proyek, design token, pustaka komponen, dan setiap hasil karya punya kanvasnya sendiri, tetapi berbagi satu set token dan definisi komponen yang sama.

Baik atau tidaknya hasil tidak diukur dari jumlah fitur atau penilaian model terhadap dirinya sendiri — melainkan oleh hukum kualitas desain: kumpulan tolok ukur per domain, metrik JSON yang bisa diperiksa mesin, serta skor rubric model visual dengan versi terkunci beserta tangkapan layarnya.

## Yang bisa dibuat

| Domain | Keluaran |
|---|---|
| Desain antarmuka | UI App / Web dan spesifikasi interaksi |
| Presentasi | Slide |
| Grafis | Poster, materi media sosial, merek dan logo |
| Ilustrasi | Ilustrasi vektor dan raster |
| Cetak dan kemasan | Materi cetak, desain kemasan |
| Ruang dan gambar kerja | Gambar interior dan arsitektur |

## Repositori

| Repositori | Keterangan |
|---|---|
| [heybiubiu-dev/heybiubiu](https://github.com/heybiubiu-dev/heybiubiu) | Monorepo produk (32 paket workspace) |

## Tumpukan teknologi

- **Desktop**: Electron + React + mesin kanvas internal (`@biubiu/canvas`, `@biubiu/canvas-skia`)
- **Web / admin**: UmiJS + Tailwind v4 + Ant Design Pro
- **Server**: Hono + Zod OpenAPI, MySQL 8 + Prisma
- **Headless dan integrasi**: `@biubiu/cli` (server MCP stdio `biubiu`)

## Merek

- Warna: hitam tinta `#0A0A0C` dan lime `#CCFF00`
- Penamaan: nama produk selalu ditulis `biubiu` — scope npm `@biubiu/*`, protokol `biubiu://`, direktori konfigurasi `~/.biubiu/`, server MCP `biubiu`
- Aset ikon ada di [`assets/`](assets)

---

<sub>biubiu masih versi pengembangan dan belum dirilis untuk publik.</sub>
