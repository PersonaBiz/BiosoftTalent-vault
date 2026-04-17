---
type: sp
tags: [sp]
---

- Company-scoped candidate blacklist management.
- Public methods:
  - `GetBlacklistAsync(companyId: int)` — list blacklisted entries
  - `AddToBlacklistAsync(companyId, dto, userId)` — add candidate
  - `RemoveFromBlacklistAsync(companyId, candidateId)` — remove
  - `IsBlacklistedAsync(companyId, candidateId)` — check
  - `GetBlacklistedCandidateIdsAsync(companyId)` — set of ids
  - `GetBlacklistDataForCompaniesAsync(companyIds)` — bulk set of ids and citizen ids
- Tables used: [[CandidateBlacklist]], [[Candidate]], [[User]]
