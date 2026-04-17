---
type: table
tags: [table]
---

- Status change history for job applications.
- Fields:
  - `Id` — `int`
  - `ApplicationId` — `int`
  - `PreviousStatusId` — `int`, nullable
  - `NewStatusId` — `int`
  - `ChangedByUserId` — `int`, nullable
  - `Note` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`, nullable
- Used by: [[EmployerDashboardService]], [[GuestApplyService]], [[JobApplicationService]], [[OfferService]]
