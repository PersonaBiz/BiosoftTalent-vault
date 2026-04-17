---
type: table
tags: [table]
---

- Company-scoped blacklist of candidates to block from applications.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`
  - `CandidateId` — `int`
  - `CitizenId` — `nvarchar`, nullable
  - `Reason` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`
  - `CreatedByUserId` — `int`
- Used by: [[EmployerBlacklistService]], [[JobApplicationService]]
