---
type: sp
tags: [sp]
---

- Job offer creation, updates, candidate accept/reject/negotiate.
- Public methods:
  - `CreateOfferAsync(applicationId, dto, hrUserId)` — create offer
  - `UpdateOfferAsync(offerId, dto, hrUserId)` — update
  - `WithdrawOfferAsync(offerId, dto, hrUserId)` — withdraw
  - `GetCompanyOffersAsync(companyId, statusId?)` — HR list
  - `GetOfferForEmployerAsync(offerId, hrUserId)` — HR detail
  - `AcceptOfferAsync(offerId, candidateId)` — candidate accepts
  - `NegotiateOfferAsync(offerId, dto, candidateId)` — candidate negotiates
  - `RejectOfferAsync(offerId, dto, candidateId)` — candidate rejects
  - `GetCandidateOffersAsync(candidateId)` — candidate list
  - `GetOfferForCandidateAsync(offerId, candidateId)` — candidate detail
  - `GetOfferStatusesAsync()` — master
  - `GetLatestOfferByApplicationAsync(applicationId)` — most recent
- Tables used: [[JobOffer]], [[OfferNegotiation]], [[OfferStatus]], [[JobApplication]], [[JobApplicationLog]], [[Interview]], [[Candidate]], [[Job]], [[Company]], [[Employer]]
