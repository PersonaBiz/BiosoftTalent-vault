---
type: table
tags: [table]
---

- In-app notifications for users with optional email delivery.
- Fields:
  - `Id` — `int`
  - `UserId` — `int`
  - `Type` — `nvarchar`
  - `Title` — `nvarchar`
  - `Message` — `nvarchar`, nullable
  - `Link` — `nvarchar`, nullable
  - `ReferenceId` — `int`, nullable
  - `ReferenceType` — `nvarchar`, nullable
  - `IsRead` — `bit`
  - `EmailSent` — `bit`
  - `CreatedAt` — `datetime`
- Used by: [[EmailService]], [[NotificationService]]
