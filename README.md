# LaTeX Viewer / Renderer

Browser-based LaTeX preview and export tool built with Astro.

Live site: [https://latexviewer.pages.dev/](https://latexviewer.pages.dev/)

## What It Does

LaTeX Viewer / Renderer helps users preview, compare, and export formulas without installing a full LaTeX environment.

It is designed for:

- students checking homework and exam solutions
- researchers polishing formulas for papers and slides
- teachers preparing course material
- content creators exporting equation graphics for articles and social posts

## Features

- live LaTeX preview in the browser
- `MathJax` and `KaTeX` engine switch
- `Copy LaTeX`, `Copy SVG`, `Copy PNG`, and `Export PNG`
- shareable URLs that encode formula, mode, and engine
- local history with batch PNG export
- Chinese and English landing pages
- SEO-friendly static pages for Cloudflare Pages

## Tech Stack

- `Astro`
- browser-side `MathJax`
- browser-side `KaTeX`
- `html-to-image` via CDN
- static deployment on `Cloudflare Pages`

## Project Structure

```text
apps/site-latex-viewer/
├── public/
│   ├── logo.svg
│   ├── robots.txt
│   ├── site.webmanifest
│   └── social-card.svg
├── src/
│   ├── components/LatexStudio.astro
│   ├── config/site.ts
│   ├── data/landing.ts
│   ├── layouts/Layout.astro
│   └── pages/
│       ├── index.astro
│       └── en/index.astro
├── astro.config.mjs
├── package.json
└── wrangler.toml
```

## Local Development

From the monorepo root:

```bash
pnpm --filter @saasmatrix/site-latex-viewer dev
```

Build locally:

```bash
pnpm --filter @saasmatrix/site-latex-viewer build
```

Preview the production build:

```bash
pnpm --filter @saasmatrix/site-latex-viewer preview
```

## Deployment

The site is a static Astro app and can be deployed to Cloudflare Pages.

Recommended settings:

- Root Directory: `apps/site-latex-viewer`
- Build Command: `pnpm build`
- Build Output Directory: `dist`

You can also deploy the built output directly with Wrangler:

```bash
pnpm --filter @saasmatrix/site-latex-viewer build
HOME=$PWD/.wrangler-home wrangler pages deploy apps/site-latex-viewer/dist --project-name=latexviewer
```

## Notes

- Rendering and export share the same export surface so the visible preview and exported image stay aligned.
- History is stored in the browser only.
- The production domain configured in code is `latexviewer.app`, while the current public Pages URL is `https://latexviewer.pages.dev/`.
