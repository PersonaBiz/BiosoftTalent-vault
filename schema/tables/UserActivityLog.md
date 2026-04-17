---
type: table
tags: [table]
---

- Audit log of user actions (login, logout, password reset, etc.).
- Fields:
  - `Id` — `int`
  - `UserId` — `int`
  - `Email` — `nvarchar`
  - `RoleId` — `int`
  - `Action` — `nvarchar`
  - `IpAddress` — `nvarchar`, nullable
  - `UserAgent` — `nvarchar`, nullable
  - `Details` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`
- Used by: [[AuthService]]
