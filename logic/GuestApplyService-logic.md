---
type: logic
tags: [logic, guestapply]
---

# GuestApplyService — Business Logic

## Purpose
Allows anyone to apply to a job without creating an account, backed by PDPA consent.

## Key rules
- Consent is mandatory and recorded with IP/UA
- Candidate is created as is_guest=true user
- GuestAccessToken grants link to view status
- Duplicate email for same job blocked

## Edge cases
- Duplicate candidate merges to existing record
- Job closed → reject with clear message
- Missing consent → reject

## Notes
- Full flow is transactional — rollback on any failure
