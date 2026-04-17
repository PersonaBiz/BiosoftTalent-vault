---
type: table
tags: [table]
---

- Interview sessions scheduled for job applications.
- Fields:
  - `Id` — `int`
  - `ApplicationId` — `int`
  - `InterviewDate` — `datetime`
  - `LocationOrLink` — `nvarchar`, nullable
  - `NoteToCandidate` — `nvarchar`, nullable
  - `InternalNote` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`, nullable
  - `OrganizerUserId` — `int`, nullable
  - `InterviewRound` — `int`, nullable
  - `Status` — `nvarchar`, nullable
  - `InterviewTypeId` — `int`
- Used by: [[EmployerDashboardService]], [[HiringReportService]], [[JobApplicationService]], [[OfferService]]
