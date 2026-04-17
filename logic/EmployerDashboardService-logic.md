---
type: logic
tags: [logic, employerdashboard]
---

# EmployerDashboardService — Business Logic

## Purpose
Biggest service — employer HR workflow from posting a job to interviewing.

## Key rules
- Every method verifies the employer has access to the company/job
- Status changes write a JobApplicationLog row for history
- Create job requires an approved employer and valid company membership
- Interview creation notifies the candidate

## Edge cases
- Deleting a job soft-deletes and hides from public lists
- Applicant detail returns ML analysis only when ml_enabled for the company

## Notes
- Heavy use of ADO joins via EF includes for detail DTOs
