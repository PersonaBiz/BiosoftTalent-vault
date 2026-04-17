---
type: table
tags: [table]
---

- Master list of job posting statuses (Open, Closed, Expired).
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `ClassBadge` — `nvarchar`, nullable
- Used by: [[EmployerDashboardService]], [[HiringReportService]], [[SavedJobService]]
