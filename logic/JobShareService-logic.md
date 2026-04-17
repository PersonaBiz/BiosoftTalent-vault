---
type: logic
tags: [logic, jobshare]
---

# JobShareService — Business Logic

## Purpose
Tracks how many times a job has been shared externally.

## Key rules
- Increment is atomic per request
- No per-user tracking — just a total

## Edge cases
- Non-existent job → 404

## Notes
- Shared by OG/meta tags generated in frontend
