---
type: sp
tags: [sp]
---

- Admin-facing operations: stats, listing jobs/users/companies, audit logs.
- Public methods:
  - `GetStatsAsync()` — aggregate admin dashboard stats
  - `GetJobsAsync(filter: AdminJobFilter)` — paged jobs list
  - `GetJobByIdAsync(id: int)` — single job detail
  - `UpdateJobStatusAsync(jobId: int, statusId: int)` — change job status
  - `GetUsersAsync(filter: AdminUserFilter)` — paged users list
  - `SetUserActiveAsync(userId: int, isActive: bool)` — enable/disable user
  - `GetCompaniesAsync(filter: AdminCompanyFilter)` — paged companies
  - `SetCompanyActiveAsync(companyId: int, isActive: bool)` — enable/disable company
  - `SetCompanyVerifiedAsync(companyId: int, isVerified: bool)` — verify company
  - `GetApplicationsAsync(filter: AdminApplicationFilter)` — paged applications
  - `GetAnalyticsAsync()` — analytics data
  - `LogAuditAsync(adminUserId, adminEmail, action, entityType, entityId, details, ipAddress)` — record audit entry
  - `GetAuditLogsAsync(filter: AdminAuditLogFilter)` — query audit log
- Tables used: [[AdminAuditLog]]
