---
type: table
tags: [table]
---

- Reusable template of assessment questions scoped by company or as master.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`, nullable
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`, nullable
  - `Description` — `nvarchar`, nullable
  - `Category` — `nvarchar`
  - `DurationMinutes` — `int`
  - `PassingScore` — `int`
  - `RandomizeQuestions` — `bit`
  - `IsActive` — `bit`
  - `IsMaster` — `bit`
  - `CreatedByUserId` — `int`
  - `CreatedAt` — `datetime`
  - `UpdatedAt` — `datetime`, nullable
- Used by: [[AssessmentService]]
