---
type: logic
tags: [logic, joblike]
---

# JobLikeService — Business Logic

## Purpose
Candidate social signal for job posts.

## Key rules
- Unique per (candidate, job)
- Idempotent: like twice = single row

## Edge cases
- Unlike what was never liked → no-op

## Notes
- Used as a signal for recommendations
