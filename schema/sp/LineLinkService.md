---
type: sp
tags: [sp]
---

- Link a candidate account to a LINE user id via one-time token.
- Public methods:
  - `GenerateLinkTokenAsync(candidateId, applicationId?, companyId)` — issue token
  - `BindLineUserAsync(token, lineUserId)` — bind after LINE login
  - `UnbindLineUserAsync(candidateId)` — remove binding
- Tables used: [[LineLinkToken]], [[Candidate]]
