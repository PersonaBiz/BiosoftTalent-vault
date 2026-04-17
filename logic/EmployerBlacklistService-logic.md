---
type: logic
tags: [logic, employerblacklist]
---

# EmployerBlacklistService — Business Logic

## Purpose
Lets employers block candidates from seeing or applying to their jobs.

## Key rules
- Citizen ID is snapshotted at blacklist time (PII)
- Scope is always company — not global

## Edge cases
- Adding a candidate already on the list → idempotent no-op

## Notes
- Bulk variant avoids N+1 when filtering cross-company applicant lists
