---
type: logic
tags: [logic, geo]
---

# GeoService — Business Logic

## Purpose
Geo/routing helper used by job-to-candidate distance display.

## Key rules
- Haversine used for simple km distance (no external call)
- Routing API only for detailed travel info

## Edge cases
- ORS unavailable → return null, callers fall back to haversine

## Notes
- API key configured via IConfiguration
