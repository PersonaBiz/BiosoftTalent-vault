---
type: logic
tags: [logic, bulkimport]
---

# BulkImportService — Business Logic

## Purpose
HR workflow to upload stacks of PDF resumes and create candidate records in batch.

## Key rules
- Parsing uses PdfService + AiResumeService pipeline
- Staging row can be edited before conversion
- Converting creates Candidate + optional JobApplication per row

## Edge cases
- PDF extraction fails → status='error' with message, row stays in staging
- Duplicate email during convert → link to existing candidate

## Notes
- Runs under the `resume parsing` rate limit (5 req/min)
