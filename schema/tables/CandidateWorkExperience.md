---
type: table
tags: [table]
---

- Work history records attached to a candidate.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `CompanyName` — `nvarchar`, nullable
  - `PositionName` — `nvarchar`, nullable
  - `StartDate` — `datetime`, nullable
  - `EndDate` — `datetime`, nullable
  - `IsCurrent` — `bit`, nullable
  - `Description` — `nvarchar`, nullable
  - `JobPositionId` — `int`, nullable
- Used by: [[CandidateService]], [[GuestApplyService]]
