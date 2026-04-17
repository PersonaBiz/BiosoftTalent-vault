---
type: table
tags: [table]
---

- Sub-district (tambon) master data with zipcode and coordinates.
- Fields:
  - `Id` — `int`
  - `ZipCode` — `nvarchar`, nullable
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `DistrictId` — `int`
  - `Lat` — `float`, nullable
  - `Long` — `float`, nullable
  - `CreatedAt` — `datetime`, nullable
  - `UpdatedAt` — `datetime`, nullable
- Used by: [[CandidateService]], [[CompanyService]], [[MasterDataService]]
