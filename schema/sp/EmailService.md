---
type: sp
tags: [sp]
---

- Transactional email dispatch with logging to EmailLogs.
- Public methods:
  - `SendEmailVerificationAsync(email, verificationToken)`
  - `SendPasswordResetAsync(email, resetToken)`
  - `SendWelcomeEmailAsync(email, role)`
  - `SendNotificationEmailAsync(email, title, message, emailType='notification')`
  - `SendTestEmailAsync(email)`
  - `SendCampaignInviteEmailAsync(email, candidateName, companyName, jobTitle, inviteUrl)`
- Tables used: [[EmailLog]], [[Employer]], [[Notification]]
