---
type: table
tags: [table]
---

- Master data for interview modes (phone, onsite, video).
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `IconClass` — `nvarchar`, nullable
  - `IsActive` — `bit`, nullable
- Used by: [[EmployerDashboardService]], [[JobApplicationService]]
