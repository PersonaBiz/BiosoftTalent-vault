---
type: sp
tags: [sp]
---

- Employer-facing dashboard, job/applicant management, interview scheduling.
- Public methods:
  - `GetDashboardStatsAsync(employerId, companyId?)` — stats
  - `GetProfileAsync(userId)` — employer profile
  - `UpdateProfileAsync(userId, dto)` — update profile
  - `GetCompaniesAsync(employerId)` — employer companies
  - `GetJobsAsync(employerId, filter)` / `GetJobDetailAsync(jobId, employerId)` — jobs
  - `CreateJobAsync` / `UpdateJobAsync` / `DeleteJobAsync` — CRUD jobs
  - `GetApplicantsAsync` / `GetApplicantDetailAsync` — applicant list/detail
  - `UpdateApplicantStatusAsync(applicationId, dto, userId)` — pipeline change
  - `GetInterviewsAsync` / `CreateInterviewAsync` / `UpdateInterviewAsync` / `DeleteInterviewAsync` — interview mgmt
  - `GetApplicationStatusesAsync()` / `GetInterviewTypesAsync()` — master data
  - `GetApplicantChartAsync(employerId, year, companyId)` — chart data
- Tables used: [[Employer]], [[Company]], [[CompanyRole]], [[Job]], [[JobApplication]], [[JobApplicationLog]], [[JobApplicationStatus]], [[JobStatus]], [[JobType]], [[JobGroup]], [[JobResponsibility]], [[JobSkill]], [[Skill]], [[CandidateSkill]], [[Candidate]], [[Resume]], [[DocumentType]], [[Interview]], [[InterviewType]], [[Qualification]], [[WorkMode]], [[Province]], [[User]], [[MLCandidateAnalysis]], [[Campaign]]
