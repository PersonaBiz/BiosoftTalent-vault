---
type: table
tags: [table]
---

- Authentication user account with role and status.
- Fields:
  - `Id` — `int`
  - `Username` — `nvarchar`
  - `Email` — `nvarchar`
  - `PasswordHash` — `nvarchar`
  - `RoleId` — `int`
  - `EmailConfirmed` — `bit`
  - `EmailConfirmationToken` — `nvarchar`, nullable
  - `CreatedAt` — `datetime`
  - `LastLoginAt` — `datetime`, nullable
  - `IsActive` — `bit`
  - `IsGuest` — `bit`
  - `DeletedAt` — `datetime`, nullable
  - `TermsAcceptedAt` — `datetime`, nullable
- Used by: [[AssessmentAiService]], [[AuthService]], [[BulkImportService]], [[EmployerBlacklistService]], [[EmployerDashboardService]], [[FileCleanupService]], [[GuestApplyService]], [[JobApplicationService]], [[NotificationService]]
