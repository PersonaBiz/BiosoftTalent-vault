---
type: table
tags: [table]
---

- Hashed invite tokens used to link candidates via campaign email invitations.
- Fields:
  - `Id` — `int`
  - `TokenHash` — `nvarchar`
  - `CandidateId` — `int`
  - `CompanyId` — `int`
  - `Email` — `nvarchar`
  - `ExpiresAt` — `datetime`
  - `UsedAt` — `datetime`, nullable
  - `CreatedAt` — `datetime`
  - `CreatedByUserId` — `int`
