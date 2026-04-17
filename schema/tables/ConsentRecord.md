---
type: table
tags: [table]
---

- PDPA/consent records collected during guest application flows.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `ConsentType` — `nvarchar`
  - `ConsentText` — `nvarchar`
  - `IpAddress` — `nvarchar`
  - `UserAgent` — `nvarchar`, nullable
  - `ConsentedAt` — `datetime`
- Used by: [[GuestApplyService]]
