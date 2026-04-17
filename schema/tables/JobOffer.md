---
type: table
tags: [table]
---

- Formal offers extended to candidates for hired applications.
- Fields:
  - `Id` — `int`
  - `ApplicationId` — `int`
  - `OfferStatusId` — `int`
  - `OfferedSalary` — `decimal`
  - `OfferedPosition` — `nvarchar`, nullable
  - `StartDate` — `datetime`, nullable
  - `Benefits` — `nvarchar`, nullable
  - `Notes` — `nvarchar`, nullable
  - `CreatedByUserId` — `int`
  - `CreatedAt` — `datetime`
  - `UpdatedAt` — `datetime`, nullable
  - `ExpiresAt` — `datetime`, nullable
  - `IsDeleted` — `bit`
- Used by: [[JobApplicationService]], [[OfferService]]
