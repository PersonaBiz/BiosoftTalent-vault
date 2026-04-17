---
type: logic
tags: [logic, candidatedashboard]
---

# CandidateDashboardService — Business Logic

## Purpose
Read-only view assembling counts and recent activity for candidate home screen.

## Key rules
- Must filter by the logged-in candidate only
- Recommended jobs should match candidate profile category/skills

## Edge cases
- Candidate with no profile yet → return empty lists, not error

## Notes
- Pure aggregation — does not write to DB
