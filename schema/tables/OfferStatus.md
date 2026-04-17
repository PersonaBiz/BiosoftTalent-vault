---
type: table
tags: [table]
---

- Master list of offer statuses (PENDING, ACCEPTED, etc.).
- Fields:
  - `Id` — `int`
  - `StatusCode` — `nvarchar`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `ColorCode` — `nvarchar`, nullable
  - `Description` — `nvarchar`, nullable
  - `IsTerminal` — `bit`
- Used by: [[JobApplicationService]], [[OfferService]]
