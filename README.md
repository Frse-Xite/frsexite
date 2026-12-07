<div align="center">

# FRSEXITE® — Interactive Portfolio

**Creative Technologist, Full-Stack Web Engineer, Fashion Graphic Designer, Photographer & Post-Production Editor**

![HTML5](https://img.shields.io/badge/HTML5-060608?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-060608?style=for-the-badge&logo=css&logoColor=1572B6)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-060608?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-060608?style=for-the-badge&logo=webgl&logoColor=d8ff2e)
![GitHub Pages](https://img.shields.io/badge/Live-frsexite.web.id-d8ff2e?style=for-the-badge&logo=githubpages&logoColor=060608&labelColor=060608)

*Dark Neon Interactive Portfolio for Nakubima Arbiansyah // FRSEXITE® & Nakuma Digital Studio*

</div>

---

## Overview

**FRSEXITE®** adalah website portofolio interaktif zero-dependency bergaya **Dark Neon** (`#060608` Void Black, `#d8ff2e` Acid Volt, `#ff4d2d` Infrared Coral, `#38BDF8` Electric Cyan) yang menampilkan seluruh karya digital, fotografi, videografi, desain grafis fashion, serta ekosistem **FrseXite & Nakuma Creative**.

- **Live Website:** [https://frsexite.web.id](https://frsexite.web.id)
- **Author:** Nakubima Arbiansyah (`Frse-Xite`)

---

## Key Features

- **Kinetic Preloader & Split Curtain Reveal** — Transisi masuk presisi dengan tipografi kinetik.
- **Interactive Hero Particle Field & Shockwave Canvas** — Simulasi partikel berbasis HTML5 `<canvas>` dengan distorsi pointer, efek shockwave saat klik, dan stage perspektif 3D.
- **Dual-Layer Magnetic Custom Cursor** — Kursor magnetik dua lapis dengan label kontekstual (`VIEW`, `DRAG`, `OPEN`, `CHAT`).
- **Procedural Web Audio SFX Engine** — Efek suara mikro prosedural berbasis Web Audio API (`SFX: OFF / ON`).
- **Interactive Craft Stage** — 4 pilar keahlian dengan latar `<canvas>` generatif real-time per disiplin.
- **Selected Digital Works & Native `<dialog>` Case Studies** — Showcase interaktif untuk `luminousfoto.web.id`, `xitelabs.web.id`, dan `SaSave` dengan preview mengikuti kursor.
- **Fashion Graphic Design Archive** — Galeri arsip desain streetwear & lookbook yang dapat digeser (*draggable*) dan difilter.
- **FRSEXITE® Ecosystem Bento** — Grid bento dengan *pointer-tracking spotlight glow* yang menghubungkan seluruh kanal Instagram, TikTok, Website, dan Aplikasi.
- **Interactive WhatsApp Brief Builder** — Formulir penyusun brief proyek yang langsung terhubung ke WhatsApp (`+62 878-6896-8088`).

---

## Project Structure

```text
frsexite/
├── .github/workflows/deploy.yml   # Otomatisasi deploy GitHub Pages
├── assets/
│   ├── fashion/                   # Aset arsip desain grafis fashion
│   ├── logos/                     # Logo ekosistem FrseXite & Nakuma
│   ├── photo/                     # Sampel fotografi Luminous Foto
│   └── works/                     # Preview karya digital terpilih
├── css/styles.css                 # Sistem desain Dark Neon & layout
├── js/main.js                     # Canvas physics, Web Audio SFX, interaksi UI
├── CNAME                          # Custom domain (frsexite.web.id)
└── index.html                     # Dokumen utama portofolio
```

---

## Local Development & Deployment

Karena dibangun dengan **Zero-Dependency HTML5, CSS3, dan Vanilla ES JavaScript**, tidak diperlukan proses build:

```bash
git clone https://github.com/Frse-Xite/frsexite.git
cd frsexite
npx serve .
```

Deployment otomatis berjalan melalui **GitHub Actions** (`.github/workflows/deploy.yml`) ke **GitHub Pages** pada custom domain `frsexite.web.id`.

---

<div align="center">
  <sub>Built by <a href="https://github.com/Frse-Xite">Frse-Xite</a> // FRSEXITE® & Nakuma Digital Studio</sub>
</div>
