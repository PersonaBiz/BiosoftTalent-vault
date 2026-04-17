---
type: table
tags: [table]
---

- Short-lived access tokens for HR to view candidate resumes.
- Fields:
  - `Id` — `int`
  - `ResumeId` — `int`
  - `AccessByUserId` — `int`
  - `Token` — `nvarchar`
  - `ExpiresAt` — `datetime`
  - `CreatedAt` — `datetime`
  - `IsUsed` — `bit`
- Used by: [[DocumentAccessService]]
