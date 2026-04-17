---
type: table
tags: [table]
---

- Master list of application pipeline statuses.
- Fields:
  - `Id` — `int`
  - `StatusCode` — `nvarchar`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `ColorCode` — `nvarchar`, nullable
  - `StepOrder` — `int`
  - `IsTerminal` — `bit`, nullable
  - `CandidateActionNameTh` — `nvarchar`, nullable
  - `CandidateActionNameEn` — `nvarchar`, nullable
  - `EmployerActionNameTh` — `nvarchar`, nullable
  - `EmployerActionNameEn` — `nvarchar`, nullable
- Used by: [[EmployerDashboardService]], [[JobApplicationService]]
