---
type: table
tags: [table]
---

- Document type master data (resume, cert, transcript, etc.).
- Fields:
  - `Id` — `int`
  - `NameTh` — `nvarchar`
  - `NameEn` — `nvarchar`
  - `IconClass` — `nvarchar`, nullable
  - `IsActive` — `bit`, nullable
- Used by: [[CandidateDocumentService]], [[EmployerDashboardService]], [[JobApplicationService]]
