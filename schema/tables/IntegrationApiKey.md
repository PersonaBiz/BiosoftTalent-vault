---
type: table
tags: [table]
---

- Hashed API keys issued to companies for external integrations.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`
  - `KeyHash` — `nvarchar`
  - `KeyPrefix` — `nvarchar`
  - `Label` — `nvarchar`
  - `IsActive` — `bit`
  - `CreatedAt` — `datetime`
  - `LastUsedAt` — `datetime`, nullable
