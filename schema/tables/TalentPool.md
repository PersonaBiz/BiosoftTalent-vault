---
type: table
tags: [table]
---

- Company-curated pool of saved candidates.
- Fields:
  - `Id` — `int`
  - `CompanyId` — `int`
  - `CandidateId` — `int`
  - `SavedFromApplicationId` — `int`, nullable
  - `Notes` — `nvarchar`, nullable
  - `Tags` — `nvarchar`, nullable
  - `SavedAt` — `datetime`
- Used by: [[TalentPoolService]]
