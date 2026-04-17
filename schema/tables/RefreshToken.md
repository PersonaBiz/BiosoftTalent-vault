---
type: table
tags: [table]
---

- JWT refresh tokens for user sessions.
- Fields:
  - `Id` — `int`
  - `UserId` — `int`
  - `Token` — `nvarchar`
  - `ExpiresAt` — `datetime`
  - `CreatedAt` — `datetime`
  - `RevokedAt` — `datetime`, nullable
  - `DeviceInfo` — `nvarchar`, nullable
- Used by: [[AuthService]]
