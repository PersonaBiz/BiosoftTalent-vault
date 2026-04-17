---
type: logic
tags: [logic, savedjob]
---

# SavedJobService — Business Logic

## Purpose
Let candidates bookmark jobs for later.

## Key rules
- Unique per (candidate, job)
- Filter supports pagination and sort

## Edge cases
- Saving twice → idempotent
- Job deleted after saving → still visible in list with deleted badge

## Notes
- Used in candidate dashboard aggregate
