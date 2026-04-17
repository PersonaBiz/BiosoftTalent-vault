---
type: logic
tags: [logic, airesume]
---

# AiResumeService — Business Logic

## Purpose
Turns raw resume text into structured fields using GPT-4o-mini.

## Key rules
- Input sanitized before sending to LLM
- Rate-limited via API rate policy

## Edge cases
- LLM failure / invalid JSON → return partial result with warnings

## Notes
- Prompts are versioned; changing prompt requires regression tests
