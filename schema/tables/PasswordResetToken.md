---
type: table
tags: [table]
---

- Password reset tokens tied to users.
- Fields:
  - `Id` — `int`
  - `UserId` — `int`
  - `Token` — `nvarchar`
  - `ExpiresAt` — `datetime`
  - `CreatedAt` — `datetime`
  - `UsedAt` — `datetime`, nullable
- Used by: [[AuthService]]
