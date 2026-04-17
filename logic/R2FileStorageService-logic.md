---
type: logic
tags: [logic, r2filestorage]
---

# R2FileStorageService — Business Logic

## Purpose
Single implementation of IFileStorageService talking to R2 via AWS SDK.

## Key rules
- Public bucket for logos/covers; private for resumes/docs
- Presigned URLs default 15 minutes
- Keys are scoped by entity type + id

## Edge cases
- Upload conflict → overwrite allowed

## Notes
- Disposable: closes S3 client
