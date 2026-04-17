---
type: sp
tags: [sp]
---

- Candidate resume/document upload, listing, and primary selection.
- Public methods:
  - `UploadDocumentAsync(...)` — upload new document
  - `GetDocumentsAsync(userId: int)` — list candidate documents
  - `GetDocumentByIdAsync(id: int, userId: int)` — single document
  - `DeleteDocumentAsync(id: int, userId: int)` — soft delete
  - `SetPrimaryDocumentAsync(id: int, userId: int)` — mark as primary resume
  - `GetDocumentTypesAsync()` — list document types
- Tables used: [[Resume]], [[DocumentType]], [[Candidate]], [[Language]]
