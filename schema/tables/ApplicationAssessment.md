---
type: table
tags: [table]
---

- Assessment assigned to a specific job application, tracking status and scoring.
- Fields:
  - `Id` — `int`
  - `ApplicationId` — `int`
  - `TemplateId` — `int`
  - `AssignedByUserId` — `int`
  - `AssignedAt` — `datetime`
  - `AccessToken` — `nvarchar`
  - `StartedAt` — `datetime`, nullable
  - `SubmittedAt` — `datetime`, nullable
  - `ExpiresAt` — `datetime`
  - `Status` — `nvarchar`
  - `TotalScore` — `int`, nullable
  - `MaxScore` — `int`, nullable
  - `Percentage` — `decimal`, nullable
  - `IsPassed` — `bit`, nullable
  - `EqScoresJson` — `nvarchar`, nullable
  - `TabSwitchCount` — `int`
  - `HrNotes` — `nvarchar`, nullable
- Used by: [[AssessmentService]]
