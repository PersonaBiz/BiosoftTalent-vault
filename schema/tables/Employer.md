---
type: table
tags: [table]
---

- Employer/HR user profile linked to a user account and company.
- Fields:
  - `Id` — `int`
  - `UserId` — `int`
  - `PrefixId` — `int`, nullable
  - `FirstNameTh` — `nvarchar`
  - `LastNameTh` — `nvarchar`
  - `FirstNameEn` — `nvarchar`
  - `LastNameEn` — `nvarchar`
  - `Phone` — `nvarchar`, nullable
  - `PositionId` — `int`, nullable
  - `IsActive` — `bit`, nullable
  - `CreatedAt` — `datetime`, nullable
  - `UpdatedAt` — `datetime`, nullable
  - `DeletedAt` — `datetime`, nullable
  - `ProfileImageUrl` — `nvarchar`, nullable
  - `IsApproved` — `bit`
  - `ApprovedAt` — `datetime`, nullable
  - `ApprovedBy` — `int`, nullable
- Used by: [[AuthService]], [[CompanyService]], [[EmailService]], [[EmployerDashboardService]], [[FileCleanupService]], [[GuestApplyService]], [[JobApplicationService]], [[JobService]], [[NotificationService]], [[OfferService]], [[AssessmentService]]
