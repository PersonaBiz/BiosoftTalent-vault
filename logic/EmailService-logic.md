---
type: logic
tags: [logic, email]
---

# EmailService — Business Logic

## Purpose
Single point for SMTP sends with audit logging and retry tracking.

## Key rules
- Every send records EmailLog with sent/failed status
- Failure does not throw to caller — log and continue
- Mailtrap in dev, SMTP in prod

## Edge cases
- Retries up to N times before marking failed
- Invalid email address → mark failed immediately

## Notes
- Future: enqueue via background job for reliability
