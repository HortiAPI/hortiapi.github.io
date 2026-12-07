---
layout: default
title: direct-debit use-case
permalink: /use-case/direct-debit
profile: direct-debit
sample: direct-debit
---

# Direct Debit

The direct-debit order kind (`order/kind:direct-debit`) enables suppliers and buyers in the horticultural supply chain to settle transactions through SEPA B2B direct debit. Instead of the buyer initiating the payment, the supplier submits an order that triggers a bank collection from the buyer's account once the invoice date has passed.

The direct-debit process is operated by [AI2](https://ai2.nl), the independent payment collection service for the ornamental horticulture sector. AI2 runs the batch collection process, interfaces with the bank, and handles settlement to the supplier. If an order is rejected, contact AI2 for follow-up.

### How it works

A direct-debit order is created via `POST /order` with `kind: order/kind:direct-debit`. There are two ways to do this.

The simple way is one message: the complete order with `action: order/action:submit`. AI2 checks the order automatically and answers directly with the state `ready`, or with `manual-review` when AI2 first looks at it by hand, for example because the amount is higher than expected.

The extended way starts without an action. The order is then a `draft`, which allows modification, including adding, updating, or removing order lines. A draft is never collected. When it is complete, the order is sent again with its id and `action: order/action:submit`, with the same answer as in the simple way. An order that is `ready` or in `manual-review` can be taken back to `draft` with `action: order/action:revise`. Each line specifies the product (identified by VBN industry code and manufacturer GLN), price type `invoice`, quantity in boxes, packing configuration, and trade references.

The supplier and customer are matched by their AI2 account numbers (e.g. `ai2/account-number:99991`), allowing the server to resolve company details and GLNs automatically.

Once the invoice date has passed, a batch process run by AI2 (Monday–Friday, 13:00–13:30, provisional; final timing to be confirmed) picks up all orders that are `ready` and advances them to `awaiting-processing`. At that point the order is locked and can no longer be modified. The collection is then submitted to the bank, and the order moves into the `collection-in-progress` state, during which the SEPA B2B or SEPA Core return period still applies. Once the funds have been settled to the supplier, the order reaches `payout-settled`.

The AI2 batch number is incremented for every batch run. Normally, one batch is processed per business day, although technically multiple batches can be processed on the same day. The corresponding batch numbers are added to the order's resources using `ai2/collection-batch:1234` for collection batches and `ai2/payment-batch:1238` for payment batches. Together with the batch number, the point in time the batch ran is added, in UTC: `ai2/collection-date:2026-11-24T14:30:00Z` and `ai2/payment-date:2026-11-26T14:30:00Z`.

### Order status

Use `GET /order/{id}` to retrieve the latest status of the order. The status is updated as the order progresses thought the AI2 processing stages.

## Order states

The follwing `order.state` values apply when `kind` is `order/kind:direct-debit`

- `order/direct-debit-state:draft`

  The order is being prepared and can be modified or deleted. A draft is not collected: it has to be submitted with `order/action:submit` first.

- `order/direct-debit-state:ready`

  The order is accepted. It will be picked up by the AI2 batch process (batch window: Monday–Friday, 13:00–13:30, provisional; final timing to be confirmed) once the invoice date has passed. Until then it can be taken back to draft with `order/action:revise`.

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

{::nomarkdown}
{% include use-case-profile.html %}
{:/nomarkdown}

### See also

- [Direct-debit sample](/sample/direct-debit) — full request/response walkthrough
- [resource ai2/account-number](/resource/ai2/account-number)
- [resource ai2/review-reason](/resource/ai2/review-reason)
- [resource ai2/collection-batch](/resource/ai2/collection-batch)
- [resource ai2/collection-date](/resource/ai2/collection-date)
- [resource ai2/payment-batch](/resource/ai2/payment-batch)
- [resource ai2/payment-date](/resource/ai2/payment-date)
