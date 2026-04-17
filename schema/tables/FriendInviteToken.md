---
type: table
tags: [table, social]
---

- Shareable friend invite link. One active token per inviter; reusable by multiple people.
- Mirrors [[CampaignInviteToken]] pattern.
- Fields:
  - `Id` — `int`
  - `InviterCandidateId` — `int`, FK → [[Candidate]]
  - `TokenHash` — `nvarchar(128)` — SHA256 of raw token
  - `ExpiresAt` — `datetime2` — default +30 days
  - `CreatedAt` — `datetime2`
- Computed: `IsExpired`, `IsValid`
- Indexes:
  - Unique: `TokenHash`
  - `InviterCandidateId`
- Used by: [[FriendshipService]]
