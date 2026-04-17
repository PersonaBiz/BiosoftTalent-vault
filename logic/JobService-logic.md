---
type: logic
tags: [logic, job]
---

# JobService — Business Logic

## Purpose
Public job board + employer job management.

## Key rules
- Filter by status=Open by default for public views
- Recommendations match candidate's skills and category
- Creator must be a member of the company

## Edge cases
- Expired jobs (ExpiresAt past) excluded from public lists
- Hidden salary respects is_salary_hidden flag

## Notes
- Uses IMemoryCache for master data lookups
