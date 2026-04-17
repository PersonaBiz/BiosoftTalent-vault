---
type: table
tags: [table, social]
---

- Candidate-to-candidate friendship. One row per pair regardless of direction.
- Fields:
  - `Id` — `int`
  - `RequesterId` — `int`, FK → [[Candidate]]
  - `AddresseeId` — `int`, FK → [[Candidate]]
  - `Status` — `nvarchar(20)` — `Pending` / `Accepted` / `Declined`
  - `Message` — `nvarchar(280)`, nullable
  - `CreatedAt` — `datetime2`
  - `RespondedAt` — `datetime2`, nullable
  - `MinCandidateId` — `int`, computed persisted `CASE WHEN requester < addressee THEN requester ELSE addressee END`
  - `MaxCandidateId` — `int`, computed persisted (inverse)
- Indexes:
  - Unique: `(MinCandidateId, MaxCandidateId)` — prevents bidirectional duplicates
  - `(AddresseeId, Status)` — incoming pending queries
  - `(RequesterId, Status)` — outgoing pending queries
- FK: `OnDelete Restrict` (both sides)
- Used by: [[FriendshipService]], [[CandidateDiscoveryService]], [[JobRecommendationService]]
