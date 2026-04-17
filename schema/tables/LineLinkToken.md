---
type: table
tags: [table]
---

- Hashed tokens to link a candidate account to a LINE user.
- Fields:
  - `Id` — `int`
  - `TokenHash` — `nvarchar`
  - `CandidateId` — `int`
  - `ApplicationId` — `int`, nullable
  - `CompanyId` — `int`
  - `ExpiresAt` — `datetime`
  - `UsedAt` — `datetime`, nullable
  - `CreatedAt` — `datetime`
- Used by: [[GuestApplyService]], [[LineLinkService]]
