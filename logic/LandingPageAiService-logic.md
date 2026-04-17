---
type: logic
tags: [logic, landingpageai]
---

# LandingPageAiService — Business Logic

## Purpose
One-click AI draft of a company landing page using company data.

## Key rules
- Requires ai_enabled on company
- Counts toward AI monthly limit

## Edge cases
- Quota exceeded → reject with 429

## Notes
- Output is a draft — employer edits before publishing
