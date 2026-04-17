---
type: sp
tags: [sp]
---

- Like/unlike jobs and aggregate counts.
- Public methods:
  - `LikeJobAsync(jobId, userId)` — like
  - `UnlikeJobAsync(jobId, userId)` — unlike
  - `IsJobLikedAsync(jobId, userId)` — check
  - `GetLikeCountAsync(jobId)` — count
  - `GetLikeStatusAsync(jobId, userId)` — combined
- Tables used: [[JobLike]], [[Job]], [[Candidate]]
