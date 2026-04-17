---
type: sp
tags: [sp]
---

- Time-boxed HR access tokens for downloading candidate documents.
- Public methods:
  - `GenerateAccessTokenAsync(resumeId, hrUserId, expiryMinutes=15)` — issue token
  - `ValidateAndGetDocumentAsync(token)` — validate and fetch resume
  - `GeneratePresignedUrlAsync(resumeId, userId)` — short-lived R2 URL
- Tables used: [[DocumentAccessToken]], [[Resume]]
