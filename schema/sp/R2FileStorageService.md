---
type: sp
tags: [sp]
---

- Cloudflare R2 file storage client for public and private buckets.
- Public methods:
  - `UploadPublicFileAsync(stream, key, contentType)`
  - `UploadPrivateFileAsync(stream, key, contentType)`
  - `DeletePublicFileAsync(key)`
  - `DeletePrivateFileAsync(key)`
  - `GetPublicUrl(key)`
  - `GetPresignedUrl(key, expiryMinutes=15)`
  - `ListPrivateObjectsAsync(prefix, ct)`
  - `ListPublicObjectsAsync(prefix, ct)`
  - `DownloadPrivateFileAsync(key)`
  - `PrivateObjectExistsAsync(key)`
  - `PublicObjectExistsAsync(key)`
  - `Dispose()`
