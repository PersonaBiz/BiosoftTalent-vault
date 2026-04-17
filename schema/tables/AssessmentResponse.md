---
type: table
tags: [table]
---

- Candidate answers for assessment questions.
- Fields:
  - `Id` — `int`
  - `ApplicationAssessmentId` — `int`
  - `QuestionId` — `int`
  - `CandidateAnswerJson` — `nvarchar`, nullable
  - `IsCorrect` — `bit`, nullable
  - `ScoreEarned` — `int`
  - `AnsweredAt` — `datetime`
- Used by: [[AssessmentService]]
