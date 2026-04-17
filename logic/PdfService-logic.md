---
type: logic
tags: [logic, pdf]
---

# PdfService — Business Logic

## Purpose
Low-level PDF reader used by bulk import and resume AI pipelines.

## Key rules
- Streams processed synchronously (small files)
- Encrypted PDF → throw with clear message

## Edge cases
- Corrupt PDF → catch and return empty with log

## Notes
- No state; pure utility
