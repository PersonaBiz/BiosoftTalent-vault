---
type: table
tags: [table]
---

- Recruitment campaigns (JobFair, CareerPage, QR, General) with invite tracking.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`
  - `Name` — `nvarchar`
  - `Code` — `nvarchar`
  - `CampaignType` — `nvarchar`
  - `JobId` — `int`, nullable
  - `FormMode` — `nvarchar`
  - `IsActive` — `bit`
  - `ExpiresAt` — `datetime`, nullable
  - `CreatedAt` — `datetime`
  - `CreatedBy` — `int`, nullable
- Used by: [[CampaignService]], [[EmployerDashboardService]], [[GuestApplyService]], [[JobApplicationService]]
