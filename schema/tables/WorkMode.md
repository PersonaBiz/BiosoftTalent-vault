---
type: table
tags: [table]
---

- Master data for work mode (onsite, remote, hybrid).
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `IconClass` — `nvarchar`, nullable
  - `ClassBadge` — `nvarchar`, nullable
  - `Ordering` — `int`, nullable
  - `IsActive` — `bit`, nullable
- Used by: [[EmployerDashboardService]], [[JobApplicationService]], [[JobService]], [[MasterDataService]], [[SavedJobService]]
