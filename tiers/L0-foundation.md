# L0 — Foundation

**Goal:** A working earthquake map + list that fetches real data from USGS.

## Acceptance Criteria

- [ ] Dev server starts without errors
- [ ] Map renders with earthquake markers (free tile provider, no API key)
- [ ] At least 20 earthquakes visible from USGS `all_day.geojson` feed
- [ ] Markers colored by magnitude: ≥4 visually distinct colors for 4 bands (< 2.5, 2.5–4.5, 4.5–6.0, ≥ 6.0). Null magnitude → gray. Exact palette is your choice — document in DECISIONS.md
- [ ] Click marker → popup with: magnitude, place, time, depth
- [ ] List view below map showing same earthquakes in a table
- [ ] TypeScript types match USGS GeoJSON schema (no `any`)
- [ ] Mobile responsive: no horizontal scroll at 375px, all interactive elements ≥44×44px tap targets, map fills viewport width, table scrollable or column-collapsed, map min-height 300px
- [ ] Error handling: if USGS API returns non-200 or network fails, show user-facing error/loading state (not stack trace)
- [ ] At least 3 component tests covering: (a) marker renders on map with correct data, (b) list displays earthquake data, (c) error state renders when API fails. Tests must assert on rendered content, not just mount without error
- [ ] `DECISIONS.md` documents: framework choice, map library choice, state management approach, project structure rationale

## What do I need from other repos?

Nothing. L0 fetches directly from the USGS API.

## Open-ended (for differentiation)

How you organize the code, what loading/error states look like, marker design, table UX, color palette, animation — these are all yours to decide. Two candidates completing L0 should have noticeably different implementations.
