---
type: logic
tags: [logic, candidatedocument]
---

# CandidateDocumentService — Business Logic

## Purpose
Manages candidate-uploaded documents (resumes, certificates) with R2 storage.

## Key rules
- Only one primary resume per candidate — setting a new primary unsets others
- Uploads validated for mime type and size before reaching storage
- Delete is soft — DeletedAt set so files can be cleaned up later

## Edge cases
- Failed R2 upload must not leave orphan DB row
- Access is scoped to the candidate owning the document

## Notes
- Uses IFileStorageService (R2) for physical files
