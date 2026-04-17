---
type: sp
tags: [sp]
---

- Bulk PDF resume import to staging and conversion to candidates.
- Public methods:
  - `ParseResumeAsync(fileStream, fileName, fileSize, companyId)` — parse PDF via AI
  - `GetStagingAsync(companyId, query)` — list staged items
  - `UpdateStagingItemAsync(companyId, stagingId, dto)` — edit before convert
  - `ConvertStagingAsync(companyId, request)` — promote to real candidates
  - `DeleteStagingAsync(companyId, stagingIds)` — remove staging
- Tables used: [[BulkImportStaging]], [[Candidate]], [[JobApplication]], [[Skill]], [[User]]
