---
type: table
tags: [table]
---

- AI/ML scored analysis and fit level for a candidate application.
- Fields:
  - `Id` — `int`
  - `ApplicationId` — `int`
  - `JobId` — `int`
  - `MatchScore` — `decimal`
  - `FitLevel` — `nvarchar`
  - `Rank` — `int`
  - `RankTotal` — `int`
  - `StrengthsJson` — `nvarchar`, nullable
  - `RisksJson` — `nvarchar`, nullable
  - `RecommendedAction` — `nvarchar`, nullable
  - `ScoreBreakdownJson` — `nvarchar`, nullable
  - `GeneratedAt` — `datetime`
  - `IsStale` — `bit`
- Used by: [[EmployerDashboardService]], [[JobApplicationService]]
