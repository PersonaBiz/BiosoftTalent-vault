---
type: sp
tags: [sp]
---

- Recruitment campaigns (QR, career page, job fair).
- Public methods:
  - `GetCompanyCampaignsAsync(companyId)` — list
  - `GetCampaignByIdAsync(id, companyId)` — detail
  - `CreateCampaignAsync(dto, companyId, userId)` — create
  - `UpdateCampaignAsync(id, dto, companyId)` — update
  - `DeactivateCampaignAsync(id, companyId)` — soft deactivate
- Tables used: [[Campaign]], [[Job]], [[JobApplication]]
