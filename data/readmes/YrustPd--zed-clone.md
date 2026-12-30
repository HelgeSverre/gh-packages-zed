<div align="center">

<img src="public/media/logo-icon.webp" alt="Zed" width="88" height="88" />

# Zed Clone

**Pixel-perfect front-end clone of [zed.dev](https://zed.dev) — React 19 · Vite 6 · Tailwind CSS 4 · TypeScript**

[![GitHub stars](https://img.shields.io/github/stars/YrustPd/zed-clone?style=flat-square&logo=github&color=1348dc)](https://github.com/YrustPd/zed-clone/stargazers)
[![Forks](https://img.shields.io/github/forks/YrustPd/zed-clone?style=flat-square&logo=github&color=1348dc)](https://github.com/YrustPd/zed-clone/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-1348dc?style=flat-square)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646cff?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

[Features](#features) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [Structure](#project-structure) · [Rebrand](#rebranding) · [License](#license)

</div>

![Hero](docs/screenshot-hero.webp)

## Features

- **Pixel-perfect recreation** of the zed.dev landing page and 24 sub-pages — features, Delta, company, legal
- **Zero external dependency** — fonts (IBM Plex, iA Writer Quattro, Lilex), images and avatars are all self-hosted
- **Client-side routing** with a tiny hand-rolled router — no react-router, lighter bundle
- **One-file rebranding** — change `src/config/siteConfig.ts` and the whole site picks up your brand
- **Responsive** — desktop, tablet and mobile layouts with a dedicated snap carousel on small screens
- **Light / dark theme** with system preference detection, no flash of wrong theme
- **Command palette** (`Ctrl / Cmd + Shift + P`) and a searchable extensions catalog
- **Accessible & fast** — semantic HTML, lazy-loaded images, preloaded critical fonts

## Screenshots

| Desktop | Mobile |
|:---:|:---:|
| ![Desktop hero](docs/screenshot-hero.webp) | ![Mobile](docs/screenshot-mobile.webp) |

<details>
<summary><b>Full page</b> (click to expand)</summary>

![Full page](docs/screenshot-full.webp)

</details>

## Quick start

```bash
git clone git@github.com:YrustPd/zed-clone.git
cd zed-clone
npm install
npm run dev      # → http://localhost:5173
```

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server on port 5173 |
| `npm run build` | Type-check with `tsc -b`, then build to `dist/` |
| `npm run preview` | Serve the production build on port 4173 |

## Project structure

```
src/
├── components/   # Header, Hero, sections, modals, PageShell
├── pages/        # Home, feature pages, Delta pages, company & legal pages
├── config/       # siteConfig.ts — brand, title, links (single place to rebrand)
├── data/         # blog posts, extensions, contributors, extracted assets
├── hooks/        # shared hooks
├── router.tsx    # client-side routing
└── index.css     # Tailwind entry + design tokens
public/
├── fonts/        # IBM Plex Sans/Serif, iA Writer Quattro, Lilex (woff2)
├── img/          # avatars, blog images
└── media/        # logos, favicons, noise texture
docs/             # screenshots used in this README
```

## Rebranding

Everything brand-related lives in [`src/config/siteConfig.ts`](src/config/siteConfig.ts):

```ts
export const SITE_CONFIG = {
  brandName: "Zed",
  companyName: "Zed Industries",
  siteTitle: "Zed — Your last next editor",
  // ...
} as const;
```

Change the name, title, description and social/repository links in one place and every page updates.

## License

Code is released under the [MIT License](LICENSE). Zed, the Zed logo and all related marks are the property of [Zed Industries](https://zed.dev) — this project is unofficial and not affiliated with or endorsed by Zed Industries. See [NOTICE.md](NOTICE.md) for what the license does and does not cover.