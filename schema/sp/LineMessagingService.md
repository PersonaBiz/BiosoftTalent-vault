---
type: sp
tags: [sp]
---

- LINE Messaging API client wrapper.
- Public methods:
  - `PushTextAsync(lineUserId, message, channelToken)` — push text
  - `PushFlexAsync(lineUserId, flexContent, channelToken)` — push flex message
  - `ReplyAsync(replyToken, message, channelToken)` — reply
  - `VerifySignature(body, signature, channelSecret)` — webhook signature check
