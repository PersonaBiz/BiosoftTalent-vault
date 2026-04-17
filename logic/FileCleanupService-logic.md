---
type: logic
tags: [logic, filecleanup]
---

# FileCleanupService — Business Logic

## Purpose
Keeps R2 storage and DB soft-deletes in sync to limit costs and stale data.

## Key rules
- Default retention 30 days for soft-deleted files
- Scan first, then delete — never delete without scan
- Supports cancellation tokens for graceful shutdown

## Edge cases
- File exists in R2 but not DB → orphan, eligible for deletion
- DB row exists but R2 missing → log warning, don't delete row

## Notes
- Invoked by FileCleanupBackgroundService on schedule
