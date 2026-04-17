---
type: logic
tags: [logic, linelink]
---

# LineLinkService — Business Logic

## Purpose
Connects candidate records to LINE for messaging.

## Key rules
- Token single-use and expiring
- One LINE user per candidate

## Edge cases
- Already-bound candidate re-binding → replace binding

## Notes
- Used with LineMessagingService for subsequent pushes
