# QuakeScope Frontend

Open-source earthquake intelligence platform — real-time monitoring, historical analysis, risk assessment.

## What is this?

This repo is a **portfolio project template** from [Encourage](https://encourage.dev). It defines what to build, not how. You write all application code from scratch.

**Target roles:** Frontend Engineer, Full-Stack Engineer

## Prerequisites

- Node.js >= 18 LTS (or Bun/Deno — document your choice)
- npm >= 9 (or pnpm/yarn)

## Quick Start

Fork this repo, then scaffold your project with your chosen framework. Target state:

```bash
npm install && npm run dev
# localhost:3000 → map with real earthquakes
# No backend needed — L0 fetches directly from USGS API
# No API key needed — MapLibre + OpenFreeMap tiles
```

## Recommended Tech

| Category | Recommended | Alternatives |
|----------|------------|--------------|
| Framework | Next.js 15 (App Router) | React + Vite, Nuxt, SvelteKit, Remix |
| Language | TypeScript | — (TypeScript strongly recommended) |
| Styling | Tailwind v4 | CSS Modules, Styled Components, Vanilla Extract |
| Map | MapLibre GL JS via react-map-gl | Leaflet, OpenLayers, deck.gl. **Avoid Mapbox** (requires API key) |
| Tiles | OpenFreeMap (style JSON URL, free, no key) | Stadia Maps, self-hosted PMTiles |
| Charts | Recharts | D3, Chart.js, Nivo, Victory |
| Data fetching | SWR or TanStack Query | fetch + custom hooks, RTK Query |

**Fixed constraint:** Map tiles must be free and require no API key for L0.

Document your technology choices in `DECISIONS.md`.

## Tier Progression

Tiers are **sequential** — complete ALL checkboxes in L0 before starting L1. No skipping.

| Tier | What you build | Key skills |
|------|---------------|------------|
| L0 | Static map + earthquake list. Fetch from USGS directly. Tests. Error handling. | Framework setup, map library, API fetch, testing |
| L1 | Search with filters, event detail page, responsive design | Data fetching library, dynamic routes, URL state |
| L2 | Analytics dashboard (4+ charts), map enhancements, Lighthouse 90+ | Charting, canvas optimization, performance |
| L3 | WebSocket live updates, PWA + push notifications, CI/CD | WebSockets, service workers, CI/CD |

See `tiers/` directory for detailed acceptance criteria.

## When do I need other repos?

- **L0–L1:** No other repos. Fetch directly from USGS API.
- **L2:** Backend recommended (caching + faster queries). Use `contracts/api-contract.yaml` to mock.
- **L3:** Backend required (WebSocket endpoint).

## API Field Naming

When fetching from **USGS directly** (L0–L1), you get USGS field names (`magType`, `time`, `sig`, etc.).
When fetching from the **backend API** (L2+), you get snake_case fields (`mag_type`, `event_time`, `significance`, etc.).
Your frontend should handle both or normalize on fetch. See `data/mock-earthquakes.json` for the real USGS field names.

## Repo Contents

```
├── README.md              ← you are here
├── DECISIONS.md           ← document YOUR architectural choices
├── LICENSE                ← MIT
├── CONTRIBUTING.md        ← fork workflow
├── tiers/                 ← acceptance criteria per tier
├── docs/                  ← architecture guidance + data sources
├── contracts/             ← backend API spec (OpenAPI 3.1)
└── data/                  ← 50 real USGS events for offline dev
```
