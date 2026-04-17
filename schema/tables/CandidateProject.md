---
type: table
tags: [table]
---

- Projects a candidate has worked on.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `ProjectName` — `nvarchar`
  - `CompanyName` — `nvarchar`, nullable
  - `StartDate` — `datetime`, nullable
  - `EndDate` — `datetime`, nullable
  - `Description` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`, nullable
- Used by: [[CandidateService]], [[GuestApplyService]]
