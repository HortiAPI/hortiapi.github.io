---
layout: default
title: conflict/request-in-progress
permalink: /error/conflict/request-in-progress
---

# conflict
## request-in-progress

The first request with this `Idempotency-Key` is still running on the server, so there is no response to return yet.

Wait and send the request again with the same key. The `Retry-After` header gives the number of seconds to wait.

### See also

- [Idempotency](/idempotency)
