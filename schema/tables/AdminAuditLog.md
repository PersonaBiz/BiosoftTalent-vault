---
type: table
tags: [table]
---

- Audit trail of administrative actions performed by admin users.
- Fields:
  - `Id` — `int`
  - `AdminUserId` — `int`
  - `AdminEmail` — `nvarchar`
  - `Action` — `nvarchar`
  - `EntityType` — `nvarchar`
  - `EntityId` — `int`, nullable
  - `Details` — `nvarchar`
  - `IpAddress` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`
- Used by: [[AdminService]]
