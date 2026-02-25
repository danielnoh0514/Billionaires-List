# CLAUDE.md

## Project Overview

A Next.js web application that displays the top 50 billionaires and their details. Built with TypeScript, React 18, and React Query. Data is fetched from an external API (Nomad Coders).

## Tech Stack

- **Framework:** Next.js 13.2.4 (Pages Router)
- **Language:** TypeScript 4.9.5 (strict mode)
- **UI:** React 18.2.0
- **Data Fetching:** React Query 3.39.3
- **Styling:** CSS Modules + global CSS
- **Deployment:** GitHub Pages (static export via GitHub Actions)

## Project Structure

```
pages/              # Next.js pages (Pages Router)
  _app.tsx          # App wrapper with React Query provider
  index.tsx         # Home page - top 50 billionaires grid
  person/[id].tsx   # Dynamic billionaire detail page
styles/
  globals.css       # CSS reset and global styles
public/             # Static assets (favicon, SVGs)
api.ts              # API client functions (root level)
Home.module.css     # CSS Module for home page styling
next.config.js      # Next.js configuration
.github/workflows/  # CI/CD pipeline
```

## Commands

- `npm run dev` — Start development server
- `npm run build` — Production build
- `npm run start` — Start production server
- `npm run lint` — Run ESLint (Next.js core-web-vitals preset)

## Architecture

### Data Flow

1. `api.ts` exports `getBillionaires()` and `getDetails(id)` which fetch from `https://billions-api.nomadcoders.workers.dev/`
2. Pages use React Query's `useQuery` hook for data fetching and caching
3. The `QueryClient` is initialized in `pages/_app.tsx`

### Key Types (defined in page files)

- `IBill` — Billionaire list item: `id`, `name`, `squareImage`, `netWorth`, `industries`
- `IDetail` — Full billionaire details: extends IBill with `country`, `city`, `state`, `bio`, `financialAssets`
- `IAsset` — Financial asset: `exchange`, `ticker`, `companyName`, `numberOfShares`, `currentPrice`, etc.

### Routing

- `/` — Home page showing billionaire grid
- `/person/[id]` — Detail page, receives `id` via `router.query`

### Styling

- Dark theme (background `#131d25`)
- CSS Modules for component-scoped styles
- Eric Meyer's CSS reset in `styles/globals.css`

## Linting

ESLint extends `next/core-web-vitals` with two rules disabled:
- `react/no-unescaped-entities`: off
- `@next/next/no-page-custom-font`: off

No Prettier or formatter is configured.

## Testing

No test framework is currently set up. There are no test files in the project.

## CI/CD

GitHub Actions workflow (`.github/workflows/nextjs.yml`) runs on pushes to `main`:
1. Installs dependencies
2. Builds with Next.js
3. Exports static HTML
4. Deploys to GitHub Pages

Uses Node.js 16.

## External Dependencies

- **API:** `https://billions-api.nomadcoders.workers.dev/` (no auth required)
- **Images:** Forbes image CDN at `specials-images.forbesimg.com`

## Known Issues

- Typo in `next.config.js`: `remotePatsterns` should be `remotePatterns`
- `next.config.js` nests `nextConfig` inside `module.exports` incorrectly — `reactStrictMode` is not applied
- API URLs are hardcoded in `api.ts` (no environment variables)
- No error boundary or loading/error states in pages
