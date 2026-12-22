# Paras — Portfolio

Personal portfolio and technical case studies for Paras — focused on Computer Vision and Applied AI engineering.

Live site: [https://portfolio.itsparas.workers.dev](https://portfolio.itsparas.workers.dev)

## Stack

- **Framework:** [Astro](https://astro.build) (static output)
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`, `@tailwindcss/typography`) with CSS custom properties — no `tailwind.config.js`
- **Typography:** IBM Plex Sans (`400`, `500`, `600`, `700`) and IBM Plex Mono (`400`, `500`) bundled via `@fontsource`
- **Content:** Astro Content Collections (`src/content.config.ts`) for Markdown project case studies
- **SEO:** `@astrojs/sitemap`, canonical URLs, Open Graph / Twitter metadata, `robots.txt`, and static `1200×630` preview image

## Design System

Minimalist **Warm Paper + Cobalt** palette with light/dark theme support (persisted in `localStorage` with `prefers-color-scheme` fallback and a pre-paint `<script is:inline>` to avoid theme flash):

| Token | Light | Dark |
| :--- | :--- | :--- |
| `--bg` | `#FAFAF7` | `#141413` |
| `--surface` | `#FFFFFF` | `#1E1E1C` |
| `--border` | `#E6E4DD` | `#2E2E2B` |
| `--text` | `#1A1A18` | `#F4F3EF` |
| `--muted` | `#57554E` | `#A6A39B` |
| `--accent` | `#1D4ED8` | `#60A5FA` |

## Project Structure

```text
/
├── public/
│   ├── images/              # Project screenshots (e.g. neural-face.png)
│   ├── favicon.svg          # Theme-aware monochrome SVG favicon
│   ├── og-default.png       # 1200×630 Open Graph preview image
│   └── robots.txt           # Crawler rules + sitemap pointer
├── src/
│   ├── components/
│   │   ├── FasPipelineDiagram.astro
│   │   └── ProjectCard.astro
│   ├── content/
│   │   └── projects/        # Markdown case studies
│   ├── layouts/
│   │   └── Layout.astro     # Base layout, SEO tags, sticky header & footer
│   ├── pages/
│   │   ├── projects/
│   │   │   └── [slug].astro # Dynamic case-study route
│   │   ├── 404.astro
│   │   └── index.astro
│   ├── styles/
│   │   └── global.css       # Tailwind v4 imports, @theme, and color tokens
│   └── content.config.ts    # Content Collection schema
├── astro.config.mjs
└── package.json
```

## Adding a Project Case Study

Add a new `.md` file under `src/content/projects/` with the following frontmatter (validated by [src/content.config.ts](src/content.config.ts)):

```yaml
---
title: "Project Title"
date: "Month YYYY"
summary: "Short one-to-two sentence summary."
repoUrl: "https://github.com/thedeadguy/repo"
tags:
  - Python
  - PyTorch
order: 3
metrics: # optional
  - "Metric: value"
coverImage: "/images/project.png" # optional
coverAlt: "Accessible description of the image" # optional
---
```

Astro automatically generates `/projects/<filename>/` and orders cards on `/` by `order`.

## Commands

| Command | Action |
| :--- | :--- |
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start local dev server at `http://localhost:4321` |
| `pnpm build` | Build static site and sitemap into `./dist/` |
| `pnpm preview` | Preview the production build locally |
