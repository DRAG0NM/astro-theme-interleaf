<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.svg">
    <img alt="Interleaf · 落纸之间 · Less, between the lines" src="assets/brand/banner-light.svg" width="760">
  </picture>
</p>

<p align="center">
  <i>字落有间，读来无距。</i>
</p>

<p align="center">
  <a href="https://astro.build/"><img alt="Astro 6" src="https://img.shields.io/badge/Astro-6-2b2a28?style=flat-square&logo=astro&logoColor=f5f3ee"></a>
  <a href="https://unocss.dev/"><img alt="UnoCSS" src="https://img.shields.io/badge/UnoCSS-66-2b2a28?style=flat-square&logo=unocss&logoColor=f5f3ee"></a>
  <a href="https://pianpker.pages.dev/en/"><img alt="6 languages" src="https://img.shields.io/badge/i18n-6%20languages-77736b?style=flat-square"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-77736b?style=flat-square"></a>
  <a href="https://pianpker.pages.dev"><img alt="Live demo" src="https://img.shields.io/badge/demo-pianpker.pages.dev-a54139?style=flat-square"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ｜ <a href="assets/docs/README.zh.md">简体中文</a> ｜ <a href="assets/docs/README.zh-tw.md">繁體中文</a> ｜ <a href="assets/docs/README.ja.md">日本語</a> ｜ <a href="assets/docs/README.fr.md">Français</a> ｜ <a href="assets/docs/README.ru.md">Русский</a>
</p>

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="assets/images/v1.1/home-mobile-dark.webp">
  <source media="(max-width: 640px)" srcset="assets/images/v1.1/home-mobile-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/v1.1/home-desktop-dark.webp">
  <img alt="Interleaf preview" src="assets/images/v1.1/home-desktop-light.webp">
</picture>

Interleaf is an independently maintained, multilingual static blog theme built with [Astro](https://astro.build/) and [UnoCSS](https://unocss.dev/). It is a deeply customized derivative of [Retypeset](https://github.com/radishzzz/astro-theme-retypeset), shaped around quiet reading, deliberate whitespace, warm paper tones, layered ink colors, and restrained vermilion accents.

Interleaf（落纸之间）是一个以阅读为中心的多语言静态博客主题。它用克制的留白、和纸暖色、墨色层级与少量朱红，建立安静、清晰且可长期阅读的数字排版体验。

## Features

- Astro 6 and UnoCSS
- Simplified Chinese, Traditional Chinese, English, French, Japanese, and Russian content
- Light and dark themes with Astro ClientRouter and view transitions
- Ink-inspired motion: ink-drop theme switch, block-by-block language rewrite, reading progress
- Margin sidenotes for footnotes on wide screens, note cards on small ones
- Remembers each reader's position in a post
- Refined multilingual typography and local font loading
- Markdown, MDX, KaTeX, Mermaid, table of contents, and code copy
- Image captions, galleries, zoom, and external media embeds
- SEO, Sitemap, RSS, Atom, and Open Graph images
- Responsive layout and theme-aware printing
- Giscus, Twikoo, and Waline adapters, with comments disabled by default

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/images/v1.1/post-desktop-dark.webp">
    <img alt="Post page, desktop" src="assets/images/v1.1/post-desktop-light.webp" width="600">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/images/v1.1/post-mobile-dark.webp">
    <img alt="Post page, mobile" src="assets/images/v1.1/post-mobile-light.webp" width="176">
  </picture>
</p>

## Design

Interleaf treats wabi-sabi, yūgen, mono no aware, and *ma* as editorial principles rather than decorative motifs:

- content may be complex; its presentation should remain simple;
- whitespace is an intentional pause, not an empty area to fill;
- vermilion is reserved for interaction and seal-like emphasis;
- cards, shadows, glass effects, and saturated gradients do not define the visual hierarchy;
- every visible element, animation, and value should have a reason to exist.

## Motion and Reading

Motion follows the same restraint as the layout: one easing curve, short distances, only opacity, masks and transforms, and everything turns off with the system "reduce motion" setting or `reduceMotion: true` in `src/config.ts`.

- **Theme switch**: a drop of ink lands on the toggle and bleeds across the page; switching back, the ink dries into the drop. The icon is a hollow brush ring; in dark mode a crescent swells out of it.
- **Language switch**: the visible blocks of the page lift off top to bottom, then the new language is written in block by block, left to right.
- **Entry**: text settles into the page with a short drift and soft focus; images still loading sharpen from a pale, soft state.
- **Reading aids**: a vermilion hairline shows reading progress; footnotes appear as sidenotes in the margin when there is room, otherwise as cards under the reference; the last reading position of each post is restored on return.
- **Search (disabled)**: a Pagefind-based search dialog is included but commented out. To enable it, uncomment the marked lines in `src/layouts/Layout.astro`, `src/components/Button.astro` and `astro.config.ts`; the index is built after `astro build`.

<p align="center">
  <img alt="Theme switch: a drop of ink bleeds across the page and dries back; the icon becomes a crescent" src="assets/images/v1.1/theme-switch.webp" width="760"><br>
  <sub>Theme switch: a drop of ink bleeds across the page and dries back; the icon becomes a crescent</sub>
</p>

<p align="center">
  <img alt="Language switch: blocks lift off, then the new language is written in block by block" src="assets/images/v1.1/language-switch.webp" width="760"><br>
  <sub>Language switch: blocks lift off, then the new language is written in block by block</sub>
</p>

<p align="center">
  <img alt="A vermilion seal beside the title you point at" src="assets/images/v1.1/title-seal.webp" width="760"><br>
  <sub>A vermilion seal beside the title you point at</sub>
</p>

<p align="center">
  <img alt="Footnotes open as a note card right under the reference" src="assets/images/v1.1/footnote-card.webp" width="760"><br>
  <sub>Footnotes open as a note card right under the reference</sub>
</p>

<p align="center">
  <img alt="A vermilion hairline follows your reading progress" src="assets/images/v1.1/reading-progress.webp" width="760"><br>
  <sub>A vermilion hairline follows your reading progress</sub>
</p>

## Getting Started

Use [this repository as a template](https://github.com/DRAG0NM/astro-theme-interleaf/generate), or clone it directly:

```bash
git clone https://github.com/DRAG0NM/astro-theme-interleaf.git
cd astro-theme-interleaf

corepack enable
pnpm install --frozen-lockfile
pnpm dev
```

Requirements:

- Node.js `22.12.0` or later
- pnpm `10.33.0`

Open `http://localhost:4321/` after the development server starts.

## Configuration

| Path | Purpose |
| --- | --- |
| [`src/config.ts`](src/config.ts) | Site identity, languages, theme, SEO, comments, and footer links |
| [`src/content/posts/`](src/content/posts/) | Posts grouped by category and English article title |
| [`src/content/about/`](src/content/about/) | Localized About pages |
| [`public/icons/`](public/icons/) | Favicon and Open Graph logo |
| [`public/fonts/`](public/fonts/) | Local fonts and font subsets |

Start with the [Theme Guide](src/content/posts/guides/Theme%20Guide/Theme%20Guide-en.md) before changing routing, transitions, font loading, or Markdown plugins.

## Content Organization

Keep every translation of an article in one folder named after its English title. The localized files must share the same `abbrlink`, which keeps their public URL and language-switching relationship stable:

```text
src/content/posts/articles/Quiet Summer Night/
├─ quiet-summer-night-zh.md
├─ quiet-summer-night-zh-tw.md
├─ quiet-summer-night-en.md
├─ quiet-summer-night-fr.md
├─ quiet-summer-night-ja.md
└─ quiet-summer-night-ru.md
```

Create the first localized file with:

```bash
pnpm new-post "Quiet Summer Night" zh articles
```

The command creates the English-title folder, assigns the selected language, and generates a stable `abbrlink`. Run it again with another supported language to add a translation, then replace the generated frontmatter title with the localized display title. Local article images may remain in `src/content/posts/_images/`; use a relative path matching the article folder depth.

## Verification

Run the complete local check before publishing:

```bash
pnpm lint
pnpm astro check
pnpm build
pnpm preview
```

## Deployment

Interleaf is prepared for static deployment on [Cloudflare Pages](https://pages.cloudflare.com/):

| Setting | Value |
| --- | --- |
| Build command | `pnpm build` |
| Output directory | `dist` |
| Node.js | `22.12.0` or later |
| Package manager | pnpm `10.33.0` |

The same static output can also be deployed to other platforms supported by the [Astro deployment guides](https://docs.astro.build/en/guides/deploy/).

## Acknowledgements

Interleaf is an independently customized derivative of [Retypeset](https://github.com/radishzzz/astro-theme-retypeset) by [radishzz](https://github.com/radishzzz). Retypeset provided the original Astro architecture, content model, routing, typography foundation, and component system.

The original copyright and permission notice are retained in [`LICENSE`](LICENSE). A concise record of the derivative work and Interleaf-specific changes is available in [`NOTICE.md`](NOTICE.md).

Upstream inspiration and components include:

- [Typography](https://github.com/moeyua/astro-theme-typography)
- [Fuwari](https://github.com/saicaca/fuwari)
- [Redefine](https://github.com/EvanNotFound/hexo-theme-redefine)
- [AstroPaper](https://github.com/satnaing/astro-paper)
- [heti](https://github.com/sivan/heti)
- [EarlySummerSerif](https://github.com/GuiWonder/EarlySummerSerif)

## License

This repository retains the original [MIT License](LICENSE):

```text
Copyright (c) 2025 radishzz
```

Interleaf-specific modifications are maintained by [Drag0nM](https://github.com/DRAG0NM). The original MIT copyright and permission notice must remain with copies or substantial portions of the software.

## More by DRAG0NM

- [Pare-DSH](https://github.com/DRAG0NM/Pare-DSH) — DeepSeek Harness plugin wrapping Pare's read-only AI disk investigation and approval-gated reversible cleanup.
- [Bridge-DSH](https://github.com/DRAG0NM/Bridge-DSH) — Visible delegation control panel and TLS-pinned MCP bridge for DeepSeek Harness (Web & Desktop).
- [Protean-DSH](https://github.com/DRAG0NM/Protean-DSH) — Circuit design as data: schematic, netlist, and ERC engine giving DeepSeek Harness agents a native EDA workflow.
- [Matlab-DSH](https://github.com/DRAG0NM/Matlab-DSH) — Run MATLAB / GNU Octave locally or control a signed-in MATLAB Online session from DeepSeek Harness.
- [Pare](https://github.com/DRAG0NM/Pare) — Standalone Windows desktop and CLI AI disk investigator with reviewable plans and reversible quarantine.
- [heartwork](https://github.com/DRAG0NM/heartwork) — Local-first health canvas measured against your own baseline, with an evidence-gated AI coach.
- [SiteMind](https://github.com/DRAG0NM/SiteMind) — Facility-asset cognitive multi-agent turning manuals, SOPs, tariffs, and work orders into provenance-tracked decisions.
