# oveX (Octova)

Landing page for **Octova**, a Hinglish-first tool for creating captioned, vertical short-form videos. Live site: https://ovex-seven.vercel.app/

Built with Next.js 16 (App Router, webpack), React 19, TypeScript, Tailwind CSS 3, Motion and Lenis smooth scrolling.

## Getting started

Requires Node.js 20.9 or newer.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Scripts

| Command         | What it does                         |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the dev server (webpack)       |
| `npm run build` | Create a production build            |
| `npm start`     | Serve the production build           |
| `npm run lint`  | Run ESLint                           |

## Project structure

- `src/app/` – root layout (fonts, SEO metadata, theme provider) and the single landing page
- `src/components/` – page sections (hero, demo, FAQ, pricing, early-access form, ...)
- `src/config/brand.ts` – brand name, taglines, URLs and SEO values (single source of truth)
- `src/config/content.ts` – all section copy, FAQ items, features and form options
- `src/lib/api.ts` – early-access form submission (not connected to a backend yet, so it fails closed)
- `src/lib/analytics.ts` – analytics event adapter (logs to the console in development)

## Not wired up yet

These still need real values (most are marked `TODO: CONNECT`): the early-access backend in `src/lib/api.ts`, the feedback-call link and canonical URL in `src/config/brand.ts`, and an analytics provider in `src/lib/analytics.ts`.

## Maintainer

This project is actively maintained; updates are tracked through GitHub. Made by Pushkar.
