# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server (localhost:3000)
npm run build    # Production build
npm run lint     # Run ESLint
npm run start    # Start production server
```

## Architecture

This is a **Next.js 16 app** using the **App Router** (`src/app/`), **TypeScript** (strict mode), and **Tailwind CSS v4**.

- Path alias `@/*` → `./src/*`
- Routing is file-system based under `src/app/`
- Styling uses Tailwind v4 via `@tailwindcss/postcss` — configured in `postcss.config.mjs`, not `tailwind.config.js`
- Global CSS variables for theming (light/dark) are in `src/app/globals.css`
- Fonts (Geist Sans and Geist Mono) are loaded via `next/font/google` in `src/app/layout.tsx` and applied as CSS variables

No state management library, API routes, or data fetching layer is configured yet — this is a fresh scaffold.
