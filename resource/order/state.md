---
layout: default
title: order/state
permalink: /resource/order/state
---

# order
## state

The state of this order

Currently defined states
- `order/state:open`
- `order/state:closed`
- `order/state:invoiced`



### When kind = `order/kind:direct-debit`

- `order/direct-debit-state:draft`

  The order is being prepared and can be modified or deleted. A draft is not collected: it has to be submitted with `order/action:submit` first.

- `order/direct-debit-state:ready`

  The order is accepted. It will be picked up by the batch process (starts Monday–Friday at 13:40 Dutch time) once the invoice date has passed. Until then it can be taken back to draft with `order/action:revise`.

- `order/direct-debit-state:manual-review`

  The order is parked for a manual check by AI2 and is not picked up by the batch. The reason is in the resource [`ai2/review-reason`](/resource/ai2/review-reason). AI2 approves it (`ready`) or rejects it (`rejected`); it can be taken back to draft with `order/action:revise`.

- `order/direct-debit-state:awaiting-processing`

  The order has been picked up by the batch and can no longer be modified. It is awaiting collection.

- `order/direct-debit-state:collection-in-progress`

  The direct debit has been submitted to the bank and is in the collection phase. Any received funds may still be subject to the SEPA B2B return period.

- `order/direct-debit-state:payout-settled`

  The payment has been settled to the supplier and the process is fully completed.

- `order/direct-debit-state:rejected`

  The order has been rejected and will not be processed further. This state is final for the client. Contact AI2 for more information.

- `order/direct-debit-state:deleted`

  The order has been deleted and will not be processed.

