---
type: logic
tags: [logic, hiringreport]
---

# HiringReportService — Business Logic

## Purpose
Executive summary report of hires, rejections, interview counts.

## Key rules
- Date range is optional; default = all time
- Filter by jobId for per-job funnel

## Edge cases
- Empty company → zero-filled report, not null

## Notes
- Delegated to IHiringReportRepository
