---
type: table
tags: [table]
---

- Back-and-forth salary/date negotiations on a job offer.
- Fields:
  - `Id` — `int`
  - `OfferId` — `int`
  - `ProposedBy` — `nvarchar`
  - `ProposedSalary` — `decimal`, nullable
  - `ProposedStartDate` — `datetime`, nullable
  - `Message` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`
- Used by: [[OfferService]]
