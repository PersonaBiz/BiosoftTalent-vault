---
type: table
tags: [table]
---

- Candidate resume/document file records with review status.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `FileName` — `nvarchar`, nullable
  - `FileUrl` — `nvarchar`
  - `IsPrimary` — `bit`, nullable
  - `CreatedAt` — `datetime`, nullable
  - `DocumentTypeId` — `int`
  - `FriendlyName` — `nvarchar`, nullable
  - `FileSizeKb` — `int`, nullable
  - `Status` — `nvarchar`, nullable
  - `ReviewedAt` — `datetime`, nullable
  - `ReviewedBy` — `int`, nullable
  - `RejectionReason` — `nvarchar`, nullable
  - `DeletedAt` — `datetime`, nullable
- Used by: [[AiResumeService]], [[CandidateDocumentService]], [[DocumentAccessService]], [[EmployerDashboardService]], [[FileCleanupService]], [[GuestApplyService]], [[JobApplicationService]], [[TalentPoolService]]
