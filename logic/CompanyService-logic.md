---
type: logic
tags: [logic, company]
---

# CompanyService — Business Logic

## Purpose
Central entity for employer tenant data and branded landing pages.

## Key rules
- Only approved employers can create a company
- Company slugs are globally unique (case-insensitive)
- Soft-delete via DeletedAt; hard delete not allowed to preserve FK integrity
- Plan type gates feature flags (ai_enabled, ml_enabled, campaign_enabled)

## Edge cases
- Slug collision → 409 with suggestion
- Deleted company hides all its jobs from public lists

## Notes
- Verification requires admin action via AdminService
