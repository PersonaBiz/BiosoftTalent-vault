---
type: sp
tags: [sp]
---

- Guest (no-login) application submission flow with PDPA consent.
- Public methods:
  - `SubmitGuestApplicationAsync(dto, ipAddress, userAgent)` — submit
  - `GetApplicationByTokenAsync(rawToken)` — view status via link
  - `GetJobInfoForGuestApplyAsync(jobId)` — job info for form
  - `GetCampaignInfoAsync(campaignCode)` — campaign info for form
  - `CheckDuplicateAsync(email, jobId)` — duplicate check
- Tables used: [[Candidate]], [[CandidateEducation]], [[CandidateSkill]], [[CandidateWorkExperience]], [[CandidateLanguage]], [[CandidateProject]], [[CandidateSocial]], [[JobApplication]], [[JobApplicationLog]], [[Job]], [[Company]], [[Employer]], [[Campaign]], [[Resume]], [[ConsentRecord]], [[GuestAccessToken]], [[LineLinkToken]], [[Province]], [[User]], [[Skill]]
