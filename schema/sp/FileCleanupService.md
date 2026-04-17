---
type: sp
tags: [sp]
---

- Scans R2 for files no longer referenced by DB and soft-deleted records beyond retention.
- Public methods:
  - `ScanOrphanedFilesAsync(ct)` — dry-run scan
  - `CleanupOrphanedFilesAsync(ct)` — delete orphans
  - `CleanupSoftDeletedFilesAsync(olderThanDays=30, ct)` — purge old soft-deletes
- Tables used: [[Resume]], [[Candidate]], [[Company]], [[Employer]]
