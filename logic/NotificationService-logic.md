---
type: logic
tags: [logic, notification]
---

# NotificationService — Business Logic

## Purpose
Single entry point for all notification delivery (bell + email).

## Key rules
- sendEmail flag delegates to IEmailService
- Fan-out picks active HR users for a company

## Edge cases
- Email send failure does not block in-app notification creation

## Notes
- Used by many services (offer, application, assessment, etc.)
