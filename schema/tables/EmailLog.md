---
type: table
tags: [table]
---

- Log of outbound transactional emails with status and retry info.
- Fields:
  - `Id` — `int`
  - `ToEmail` — `nvarchar`
  - `Subject` — `nvarchar`
  - `EmailType` — `nvarchar`
  - `Status` — `nvarchar`
  - `ErrorMessage` — `nvarchar`, nullable
  - `SentAt` — `datetime`
  - `AttemptCount` — `int`
- Used by: [[EmailService]]
