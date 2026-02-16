# Architecture Guidance

This document provides high-level guidance, NOT a prescribed structure. Design your own project organization and document decisions in `DECISIONS.md`.

## Key Architectural Decisions

### Map Rendering
The map is the centerpiece. Consider:
- How to render 200+ markers without lag (clustering? canvas rendering?)
- How to handle map + list synchronization (shared state? event bus?)
- Mobile: map needs ≥300px height, touch-friendly markers (≥44px tap targets)

### Data Flow
- L0–L1: Fetch from USGS API directly (GeoJSON format)
- L2+: Fetch from backend API (snake_case JSON)
- Consider normalizing data on fetch so components work with both sources

### State Management
Earthquake data needs to be shared between map and list views. Options:
- React Context (simple, good for L0)
- URL state for filters (good for shareable links)
- External store (Zustand, Jotai) if complexity grows

### Error Handling
USGS API can be slow or return errors. Consider:
- Loading states (skeleton UI, not just spinners)
- Error boundaries for map rendering failures
- Retry logic for failed API calls
- Offline fallback using `data/mock-earthquakes.json`

## What NOT to do
- Don't build a generic "earthquake API client" — keep it simple
- Don't over-optimize before you have working features
- Don't use Mapbox GL JS (requires API key, proprietary license)
