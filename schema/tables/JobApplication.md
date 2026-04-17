---
type: table
tags: [table]
---

- Candidate applications to job postings with status tracking.
- Fields:
  - `Id` — `int`
  - `JobId` — `int`
  - `CandidateId` — `int`
  - `ResumeId` — `int`, nullable
  - `CoverLetter` — `nvarchar`, nullable
  - `Notes` — `nvarchar`, nullable
  - `AppliedAt` — `datetime`, nullable
  - `UpdatedAt` — `datetime`, nullable
  - `CurrentStatusId` — `int`
  - `RejectedReason` — `nvarchar`, nullable
  - `RejectedByUserId` — `int`, nullable
  - `HiredDate` — `datetime`, nullable
  - `ApplicationSource` — `nvarchar`, nullable
  - `CampaignId` — `int`, nullable
- Used by: [[BulkImportService]], [[CampaignService]], [[EmployerDashboardService]], [[GuestApplyService]], [[JobApplicationService]], [[NotificationService]], [[OfferService]]
