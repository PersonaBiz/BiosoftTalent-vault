---
type: logic
tags: [logic, filecleanupbackground]
---

# FileCleanupBackgroundService — Business Logic

## Purpose
Periodic cleanup of orphaned and soft-deleted R2 files.

## Key rules
- Runs on a timer (daily)
- Delegates to FileCleanupService for actual work

## Edge cases
- Startup failure should not crash the app — catch and log

## Notes
- Note: this is an IHostedService, not a regular DI service
