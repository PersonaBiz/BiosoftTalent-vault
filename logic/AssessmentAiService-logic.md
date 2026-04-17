---
type: logic
tags: [logic, assessmentai]
---

# AssessmentAiService — Business Logic

## Purpose
LLM helper to bootstrap assessment content for HR.

## Key rules
- Output must be validated JSON
- Localization into TH/EN supported

## Edge cases
- LLM returns malformed JSON → retry once, then fail

## Notes
- Uses IOpenAIService wrapper for model calls
