# AGENTS.md

This document is intended for AI agents and developers working on this codebase.

## Project Overview

A product marketing site built with TanStack Start, deployed on Netlify. It displays a product catalog and individual product detail pages.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Language | TypeScript 5.7 (strict mode) |
| Deployment | Netlify (via `@netlify/vite-plugin-tanstack-start`) |

## Directory Structure

```
src/
  data/
    products.ts         # Product catalog — add/edit products here
  routes/
    __root.tsx          # Root layout (head metadata, html shell)
    index.tsx           # Homepage: product listing
    products/
      $productId.tsx    # Product detail page
  router.tsx            # TanStack Router setup
  styles.css            # Global styles (Tailwind imports + CSS variables)
public/
  placeholder.png       # Default product image placeholder
netlify.toml            # Netlify build config
vite.config.ts          # Vite plugins: TanStack Start, Netlify, Tailwind
tsconfig.json           # TypeScript config with @/* alias for src/*
```

## Key Conventions

### Routing
- File-based routing via TanStack Router in `src/routes/`
- `__root.tsx` wraps all pages with shared layout/head
- Dynamic segments use `$param` naming (e.g., `$productId.tsx`)
- API routes use `api.*.ts` pattern

### Data
- Product catalog is a static TypeScript array in `src/data/products.ts`
- The `Product` interface is defined and exported from that file

### Styling
- Tailwind CSS 4 utility classes throughout
- CSS custom properties defined in `src/styles.css`

### TypeScript
- Strict mode enabled
- Import paths use `@/` alias (maps to `src/`)
- Use `type` keyword for type-only imports

## Non-Obvious Decisions

- The Netlify Vite plugin (`@netlify/vite-plugin-tanstack-start`) handles SSR adapter configuration automatically — no manual Netlify Functions setup is needed for the app shell.
- `@tanstack/react-start` is the SSR-capable meta-framework layer on top of TanStack Router; it enables server-side rendering and server functions.

## Development Commands

```bash
npm run dev      # Start dev server on port 3000
npm run build    # Production build
netlify dev      # Full local emulation on port 8888 (includes Netlify features)
```
