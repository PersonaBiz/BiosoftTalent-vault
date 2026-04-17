---
type: table
tags: [table]
---

- Role definition for employer users within a company.
- Fields:
  - `Id` — `int`
  - `RoleCode` — `nvarchar`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `Description` — `nvarchar`, nullable
  - `IsActive` — `bit`, nullable
- Used by: [[CompanyService]], [[EmployerDashboardService]]
