---
type: table
tags: [table]
---

- District master data under a province.
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `ProvinceId` — `int`
  - `CreatedAt` — `datetime`, nullable
  - `UpdatedAt` — `datetime`, nullable
- Used by: [[CandidateService]], [[CompanyService]], [[MasterDataService]], [[SavedJobService]]
