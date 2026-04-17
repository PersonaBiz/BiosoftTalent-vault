---
type: logic
tags: [logic, jobapplication]
---

# JobApplicationService — Business Logic

## Purpose
The core HR pipeline service — owns the full application lifecycle.

## Key rules
- Blacklisted candidates cannot apply
- Every status change creates a JobApplicationLog row and notifies candidate
- Scheduling an interview sets status to INTERVIEW and notifies candidate
- Withdrawal is a terminal status — candidate cannot re-apply to same job
- Required documents are validated against Company.RequiredDocuments

## Edge cases
- Applying to closed job → reject
- Duplicate application (same job+candidate) → reject
- Withdraw after hired → rejected

## Notes
- Sends notifications via INotificationService on key events
