---
type: logic
tags: [logic, linemessaging]
---

# LineMessagingService — Business Logic

## Purpose
HTTP client to LINE Messaging API for push/reply.

## Key rules
- Signature verification required on all webhooks
- Channel credentials looked up from Company

## Edge cases
- LINE API 429 → caller retries
- Invalid signature → reject webhook with 400

## Notes
- Does not persist messages; callers log if needed
