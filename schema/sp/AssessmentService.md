---
type: sp
tags: [sp]
---

- Assessment templates, questions, assignments, candidate taking flow.
- Public methods:
  - `GetTemplatesAsync(companyId)` — list templates
  - `CloneMasterTemplateAsync(masterTemplateId, companyId, userId)` — clone master
  - `GetTemplateDetailAsync(templateId, companyId)` — detail
  - `CreateTemplateAsync(companyId, userId, dto)` — create
  - `UpdateTemplateAsync(templateId, companyId, dto)` — update
  - `DeleteTemplateAsync(templateId, companyId)` — delete
  - `AddQuestionAsync(templateId, companyId, dto)` — add question
  - `UpdateQuestionAsync(questionId, templateId, companyId, dto)` — edit question
  - `DeleteQuestionAsync(questionId, templateId, companyId)` — delete question
  - `AssignAsync(applicationId, companyId, userId, dto, baseUrl)` — assign assessment to applicant
  - `GetApplicationAssessmentsAsync(applicationId, companyId, baseUrl)` — list for applicant
  - `UpdateNotesAsync(assessmentId, companyId, dto)` — HR notes
  - `GetForCandidateAsync(token)` — candidate-facing via token
  - `StartAsync(token)` — mark started
  - `SubmitAsync(token, dto)` — submit answers and auto-score
- Tables used: [[AssessmentTemplate]], [[AssessmentQuestion]], [[AssessmentResponse]], [[ApplicationAssessment]], [[Candidate]], [[Company]], [[Employer]]
