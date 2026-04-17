---
type: logic
tags: [logic, documentaccess]
---

# DocumentAccessService — Business Logic

## Purpose
Enforces auditable, expiring access to private R2 files.

## Key rules
- Default expiry 15 minutes
- Token single-use
- Only HR of the applicant's company may request token

## Edge cases
- Expired or used token → 404/410

## Notes
- Tokens stored as random 128-char strings
