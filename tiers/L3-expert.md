# L3 — Expert

**Goal:** Real-time updates, PWA, and production readiness.

**Prerequisites:** All L2 checkboxes complete.

## Acceptance Criteria

- [ ] WebSocket connection to backend for live earthquake updates (new quakes appear without refresh)
- [ ] PWA: installable, works offline with cached data
- [ ] Push notifications for significant earthquakes (configurable threshold)
- [ ] Error boundaries: component failures don't crash the entire app
- [ ] CI/CD: GitHub Actions workflow with lint + type check + tests + build (must pass on clean clone)
- [ ] At least 12 tests total (including error boundary tests)
- [ ] `DECISIONS.md` updated: WebSocket strategy, PWA approach, CI/CD pipeline design

## What do I need from other repos?

Backend **required** (WebSocket endpoint + alerts API). Data pipeline optional.

## L3 is about reliability, not feature count

Focus on making the existing features production-grade: offline support, error recovery, CI/CD, monitoring. Don't add features for the sake of features.
