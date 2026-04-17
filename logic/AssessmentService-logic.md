---
type: logic
tags: [logic, assessment]
---

# AssessmentService — Business Logic

## Purpose
Pre-interview skills/EQ assessments assigned by HR, taken by candidates without login.

## Key rules
- Candidate access is via GUID token embedded in link (no auth)
- Auto-scoring for MC/TrueFalse; LIKERT aggregated into EQ dimensions
- Assessment expires after a configurable buffer (default 7 days)
- Tab-switch count tracked for proctoring hints

## Edge cases
- Submitting twice — second submit ignored
- Token expired → return 410 Gone

## Notes
- Master templates are system-owned and cloned into companies when used
