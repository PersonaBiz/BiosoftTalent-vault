---
type: sp
tags: [sp]
---

- Candidate saved/bookmarked jobs.
- Public methods:
  - `GetSavedJobsAsync(candidateId, filter)` — list
  - `SaveJobAsync(jobId, userId)` — save
  - `UnsaveJobAsync(jobId, userId)` — unsave
  - `IsJobSavedAsync(jobId, userId)` — check
- Tables used: [[SavedJob]], [[Job]], [[Candidate]], [[Company]], [[JobType]], [[JobStatus]], [[Province]], [[District]]
