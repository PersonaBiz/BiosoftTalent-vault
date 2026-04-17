---
type: sp
tags: [sp]
---

- Company-curated pool of candidates plus public candidate browse.
- Public methods:
  - `GetPoolAsync(companyId, query)` — list pool
  - `AddAsync(companyId, dto)` — add candidate
  - `UpdateAsync(companyId, talentPoolId, dto)` — update notes/tags
  - `RemoveAsync(companyId, talentPoolId)` — remove
  - `IsInPoolAsync(companyId, candidateId)` — check
  - `BrowseCandidatesAsync(companyId, query)` — browse available candidates
- Tables used: [[TalentPool]], [[Candidate]], [[CandidateSkill]], [[Resume]], [[Skill]], [[Job]], [[JobCategory]], [[Province]]
