---
layout: default
title: bad-request/idempotency-key-invalid
permalink: /error/bad-request/idempotency-key-invalid
---

# bad-request
## idempotency-key-invalid

The value of the `Idempotency-Key` header is not valid, for example longer than 255 characters. The request is not handled.

Send the request again with a valid key. A UUID is recommended.

### See also

- [Idempotency](/idempotency)
