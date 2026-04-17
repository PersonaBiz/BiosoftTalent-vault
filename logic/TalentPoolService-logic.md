---
type: logic
tags: [logic, talentpool]
---

# TalentPoolService — Business Logic

## Purpose
Lets employers save interesting candidates for future positions.

## Key rules
- Only visible/public candidates can be browsed
- Pool entry is unique per (company, candidate)

## Edge cases
- Removing a candidate does not delete the candidate itself

## Notes
- Tags are comma-separated strings (not normalized)
