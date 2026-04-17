---
type: table
tags: [table]
---

- User role master data (Admin, Employer, JobSeeker).
- Fields:
  - `Id` — `int`
  - `NameEn` — `nvarchar`
  - `NameTh` — `nvarchar`
  - `Description` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`, nullable
- Used by: [[AuthService]], [[CompanyService]]
