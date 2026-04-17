---
type: logic
tags: [logic, admin]
---

# AdminService — Business Logic

## Purpose
Moderation of jobs, users, and companies across tenants by platform admin.

## Key rules
- Every destructive or status-changing action should be audited to AdminAuditLogs
- Moderation must work across all companies (no tenant scoping)
- Verification flag gates features that depend on trusted company identity

## Edge cases
- Deactivating a user cascades to their applications/sessions indirectly via IsActive checks
- Audit details must include the acting admin email for traceability

## Notes
- Most logic is delegated to IAdminRepository; this service is a thin facade
