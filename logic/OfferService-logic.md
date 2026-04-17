---
type: logic
tags: [logic, offer]
---

# OfferService — Business Logic

## Purpose
Manages the post-interview offer phase including negotiation rounds.

## Key rules
- Accepting an offer transitions application to HIRED
- Withdrawing or rejecting is terminal for that offer
- Negotiations append OfferNegotiation rows, don't mutate the offer
- Only HR of owning company can create/update

## Edge cases
- Accepting an already-rejected offer → conflict
- Offer expired → auto status change on next read

## Notes
- Sends candidate notifications on every state change
