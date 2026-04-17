---
type: table
tags: [table]
---

- Social media links for a candidate.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `PlatformId` — `int`
  - `Url` — `nvarchar`
  - `CreatedAt` — `datetime`, nullable
- Used by: [[CandidateService]], [[GuestApplyService]]
