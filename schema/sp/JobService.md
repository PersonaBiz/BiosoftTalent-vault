---
type: sp
tags: [sp]
---

- Public and employer job listing, creation, update, grid views.
- Public methods:
  - `GetJobsAsync(filter: JobFilter)` — paged jobs
  - `GetJobsGridAsync(filter)` / `GetJobsGridMapAsync(mapFilter)` — grid/map
  - `GetJobSuggestionsAsync(term)` — autocomplete
  - `GetProvincesWithJobCountAsync(term)` / `GetCategoriesWithJobCountAsync(term, limit)` — aggregates
  - `GetWorkModesAsync()` — work modes list
  - `GetJobAsync(id)` / `GetJobViewAsync(id)` — detail
  - `GetRecommendedJobsAsync(userId, count)` — recommendation
  - `CreateJobAsync(dto, userId)` / `UpdateJobAsync(id, dto, userId)` / `DeleteJobAsync(id, userId)` — CRUD
- Tables used: [[Job]], [[Company]], [[Employer]], [[EmployerCompany]], [[JobType]], [[JobCategory]], [[JobResponsibility]], [[JobSkill]], [[CandidateSkill]], [[Skill]], [[Gender]], [[Qualification]], [[WorkMode]], [[Province]]
