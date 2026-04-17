---
type: table
tags: [table]
---

- Hashed tokens granting guest applicants access to their application status.
- Fields:
  - `Id` — `int`
  - `TokenHash` — `nvarchar`
  - `CandidateId` — `int`
  - `ApplicationId` — `int`, nullable
  - `ExpiresAt` — `datetime`
  - `CreatedAt` — `datetime`
  - `LastAccessedAt` — `datetime`, nullable
- Used by: [[GuestApplyService]]
