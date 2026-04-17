---
type: sp
tags: [sp]
---

- In-app notifications with optional email delivery.
- Public methods:
  - `CreateAsync(userId, type, title, message?, link?, referenceId?, referenceType?, sendEmail=false)` — create one
  - `CreateForCompanyHRsAsync(companyId, type, title, ...)` — fan out to all HRs
  - `GetUserNotificationsAsync(userId, page=1, pageSize=20)` — list
  - `MarkAsReadAsync(notificationId, userId)` — mark single read
  - `MarkAllAsReadAsync(userId)` — mark all read
  - `GetUnreadCountAsync(userId)` — unread count
- Tables used: [[Notification]], [[User]], [[Company]], [[Employer]], [[Candidate]], [[Job]], [[JobApplication]]
