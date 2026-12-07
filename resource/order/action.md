---
layout: default
title: order/action
permalink: /resource/order/action
---

# order
## action

The action to execute on this order

Currently defined actions
- order/action:send-clockt

### When kind = `order/kind:direct-debit`

- `order/action:submit`

  Asks AI2 to accept the order. Can be sent with a new order or with a draft. The answer has the state `ready` or `manual-review`.

- `order/action:revise`

  Takes an order that is `ready` or in `manual-review` back to `draft`, to change or delete it.

See the [direct-debit use case](/use-case/direct-debit).
