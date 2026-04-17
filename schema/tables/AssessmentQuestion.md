---
type: table
tags: [table]
---

- Questions belonging to an assessment template.
- Fields:
  - `Id` — `int`
  - `TemplateId` — `int`
  - `QuestionTextTh` — `nvarchar`
  - `QuestionTextEn` — `nvarchar`, nullable
  - `QuestionType` — `nvarchar`
  - `EqDimension` — `nvarchar`, nullable
  - `OptionsJson` — `nvarchar`, nullable
  - `CorrectAnswerJson` — `nvarchar`, nullable
  - `ScoreWeight` — `int`
  - `DisplayOrder` — `int`
- Used by: [[AssessmentService]]
