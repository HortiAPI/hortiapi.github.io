---
layout: default
title: ai2/review-reason
permalink: /resource/ai2/review-reason
---

# ai2
## review-reason

Why a direct-debit order is in the state `order/direct-debit-state:manual-review`. The resource is on the order as long as it is in that state.

Currently defined reasons
- `ai2/review-reason:amount-above-expected`

  The amount is higher than expected for this supplier and customer.

- `ai2/review-reason:onboarding`

  The supplier or the customer is being onboarded at AI2. This can be a new party, or a party that moved to other software.

- `ai2/review-reason:manual`

  Parked by an AI2 employee.

### See also

- [direct-debit use case](/use-case/direct-debit)
- [order/state](/resource/order/state)
