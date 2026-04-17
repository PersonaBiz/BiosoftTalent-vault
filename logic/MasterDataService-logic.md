---
type: logic
tags: [logic, masterdata]
---

# MasterDataService — Business Logic

## Purpose
Single place for slow-changing reference data with in-memory caching.

## Key rules
- All getters cache results in IMemoryCache
- Admin edits call Invalidate* to flush

## Edge cases
- Cache miss falls through to DB seamlessly

## Notes
- Cache keys use constants so invalidation is consistent
