---
type: table
tags: [table]
---

- Master data of job position titles referenced by work experience.
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `IsActive` — `bit`, nullable
  - `CreatedAt` — `datetime`, nullable
  - `UpdatedAt` — `datetime`, nullable
- Used by: [[CandidateService]]
