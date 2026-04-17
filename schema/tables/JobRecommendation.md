---
type: table
tags: [table, social]
---

- One candidate recommends a job to a friend. Tracked as entity (not just notification) for dedupe + analytics.
- Fields:
  - `Id` — `int`
  - `JobId` — `int`, FK → [[Job]], OnDelete Cascade
  - `FromCandidateId` — `int`, FK → [[Candidate]], OnDelete Restrict
  - `ToCandidateId` — `int`, FK → [[Candidate]], OnDelete Restrict
  - `Note` — `nvarchar(500)`, nullable
  - `CreatedAt` — `datetime2`
  - `ReadAt` — `datetime2`, nullable
- Indexes:
  - Unique: `(JobId, FromCandidateId, ToCandidateId)` — prevents spam
  - `(ToCandidateId, CreatedAt)` — feed query
- Used by: [[JobRecommendationService]], [[NotificationService]]
