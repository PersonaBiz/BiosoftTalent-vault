---
type: logic
tags: [logic, candidate]
---

# CandidateService — Business Logic

## Purpose
Owns candidate profile data and the sub-collections that build a resume.

## Key rules
- Each write verifies ownership by userId before applying changes
- Skills can be free-text (custom_skill_name) or FK to Skill master
- Profile visibility ('public'/'standard'/'private') controls search exposure

## Edge cases
- Deleting the last primary skill/education leaves the candidate with empty list — allowed
- Birthday/nationality/ethnicity/languages are optional per recent changes

## Notes
- Most mutations are standalone inserts — no long transactions
