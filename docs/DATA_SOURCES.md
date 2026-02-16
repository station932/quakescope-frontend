# Data Sources

## USGS Earthquake API

Free, public, no authentication required.

### Real-time Feeds (CDN-hosted, no rate limit)

```
GET https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson    ← L0 uses this
GET https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_month.geojson
GET https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_day.geojson
```

Response is GeoJSON FeatureCollection. Each feature has:
- `properties.mag` — magnitude (-2 to ~9.5)
- `properties.place` — human-readable location
- `properties.time` — epoch milliseconds
- `properties.alert` — PAGER: green/yellow/orange/red (usually null)
- `properties.tsunami` — 0 or 1
- `properties.sig` — significance (0-3000+)
- `geometry.coordinates` — [longitude, latitude, depth_km]

Full field reference: see `data/mock-earthquakes.json` for a real USGS response with all fields.

### Map Tiles

MapLibre GL JS uses **style JSON URLs**, not tile URLs:

| Provider | URL | Limits |
|----------|-----|--------|
| OpenFreeMap | `https://tiles.openfreemap.org/styles/liberty` | No key, no limits |
| Stadia Maps | (see their docs) | 200k free tiles/month |

**react-map-gl** supports both Mapbox and MapLibre. Set `mapLib` to `maplibre-gl`.

### Magnitude Color Scale

| Magnitude | Color | Meaning |
|-----------|-------|---------|
| null | Gray | Unknown |
| < 2.5 | Green | Minor — rarely felt |
| 2.5 – 4.5 | Yellow | Light — felt, minor damage |
| 4.5 – 6.0 | Orange | Moderate — structural damage |
| ≥ 6.0 | Red | Strong to great — serious damage |

Exact palette is your choice — document in DECISIONS.md.
