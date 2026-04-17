---
type: table
tags: [table]
---

- Staging area for bulk-imported resumes before conversion to candidates.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`
  - `FileName` — `nvarchar`
  - `FirstNameTh` — `nvarchar`, nullable
  - `LastNameTh` — `nvarchar`, nullable
  - `FirstNameEn` — `nvarchar`, nullable
  - `LastNameEn` — `nvarchar`, nullable
  - `Email` — `nvarchar`, nullable
  - `Phone` — `nvarchar`, nullable
  - `ExpectedSalaryMin` — `decimal`, nullable
  - `TotalExperienceYears` — `int`, nullable
  - `RawText` — `nvarchar`, nullable
  - `ParsedJson` — `nvarchar`, nullable
  - `Status` — `nvarchar`
  - `ErrorMessage` — `nvarchar`, nullable
  - `ConvertedCandidateId` — `int`, nullable
  - `CreatedAt` — `datetime`
  - `ConvertedAt` — `datetime`, nullable
- Used by: [[BulkImportService]]
