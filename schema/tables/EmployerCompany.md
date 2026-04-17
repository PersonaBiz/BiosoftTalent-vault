---
type: table
tags: [table]
---

- Join table linking employers to companies with role.
- Fields:
  - `EmployerId` — `int`
  - `CompanyId` — `int`
  - `IsActive` — `bit`
  - `CreatedAt` — `datetime`, nullable
  - `CompanyRoleId` — `int`
- Used by: [[CompanyService]], [[EmployerDashboardService]], [[JobService]]
