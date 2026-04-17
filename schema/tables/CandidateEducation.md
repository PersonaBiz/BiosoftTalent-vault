---
type: table
tags: [table]
---

- Education history records attached to a candidate.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `InstitutionName` — `nvarchar`, nullable
  - `StartYear` — `int`, nullable
  - `EndYear` — `int`, nullable
  - `MajorId` — `int`, nullable
  - `QualificationId` — `int`, nullable
  - `MajorName` — `nvarchar`, nullable
- Used by: [[CandidateService]], [[GuestApplyService]]
