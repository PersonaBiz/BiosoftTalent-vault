---
type: table
tags: [table]
---

- Skills associated with a candidate with proficiency and experience.
- Fields:
  - `Id` — `int`
  - `CandidateId` — `int`
  - `SkillId` — `int`, nullable
  - `CustomSkillName` — `nvarchar`, nullable
  - `SkillVersion` — `nvarchar`, nullable
  - `LastUsedYear` — `int`, nullable
  - `ExperienceYears` — `int`, nullable
  - `ProficiencyLevel` — `nvarchar`, nullable
- Used by: [[CandidateService]], [[EmployerDashboardService]], [[GuestApplyService]], [[JobService]], [[TalentPoolService]]
