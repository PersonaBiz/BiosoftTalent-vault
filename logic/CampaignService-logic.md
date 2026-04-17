---
type: logic
tags: [logic, campaign]
---

# CampaignService — Business Logic

## Purpose
Trackable landing/form links for recruiting channels.

## Key rules
- Campaign code is unique per company
- Expired campaigns reject new applications
- Campaign type determines default form_mode (Quick/Full)

## Edge cases
- Deactivated campaign → existing applications preserved but new blocked

## Notes
- Reporting on applications per campaign is via JobApplication.CampaignId
