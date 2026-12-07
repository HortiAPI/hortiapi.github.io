---
layout: default
title: unprocessable-content/idempotency-key-reused
permalink: /error/unprocessable-content/idempotency-key-reused
---

# unprocessable-content
## idempotency-key-reused

The `Idempotency-Key` of the request was used before, with another request: another body, or the same body with another `x-company-id`, `x-facility-id`, `x-language` or `x-language-mode` header. A key belongs to one request.

Use a new key for a new request. Keep the key only when you send the same request again.

### See also

- [Idempotency](/idempotency)
