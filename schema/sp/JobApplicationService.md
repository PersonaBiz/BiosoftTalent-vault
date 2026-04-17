---
type: sp
tags: [sp]
---

- Candidate apply, list applications, HR review, interview scheduling.
- Public methods:
  - `ApplyAsync(dto: ApplyJobDto, candidateId: int)` — submit application
  - `GetMyApplicationsAsync(candidateId)` — candidate's applications
  - `GetApplicationAsync(applicationId, userId)` — detail for candidate
  - `WithdrawAsync(applicationId, candidateId)` — withdraw
  - `HasAppliedAsync(jobId, candidateId)` — check
  - `GetCompanyApplicationsAsync(companyId, page, pageSize, statusId?, source?)` — HR list
  - `GetApplicationForHRAsync(applicationId, hrUserId)` — HR detail
  - `UpdateStatusAsync(applicationId, dto, hrUserId)` — change status
  - `ScheduleInterviewAsync(applicationId, dto, hrUserId)` — schedule interview
- Tables used: [[JobApplication]], [[JobApplicationLog]], [[JobApplicationAttachment]], [[JobApplicationStatus]], [[Candidate]], [[CandidateBlacklist]], [[Job]], [[Company]], [[Employer]], [[Resume]], [[DocumentType]], [[Interview]], [[InterviewType]], [[Qualification]], [[WorkMode]], [[Province]], [[JobType]], [[JobOffer]], [[OfferStatus]], [[MLCandidateAnalysis]], [[User]], [[Campaign]]
