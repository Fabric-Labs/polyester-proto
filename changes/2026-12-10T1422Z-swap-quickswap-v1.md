---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

A partial fill can leave the destination below the withdrawal minimum for its
asset and network. The receipt now shows that destination as `NOT_SENT` with
reason `DESTINATION_BELOW_MINIMUM` and the unsent amount in whole token units.
The swap can still refund intermediate funds or return untraded input. When
no withdrawal is sent, it ends `CLOSED`.

## How clients use it

Read the receipt using `GET /v1/quickswaps/{swap_id}` or ConnectRPC with
the idempotency key used to create the swap.

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"idempotencyKey":"order-123"}
```

Use `isTerminal` to decide when polling can stop. A refund or return can
still be in progress while the destination is already `NOT_SENT`.

## Migration

Handle the new reason in exhaustive enum switches. Clients that previously
treated every `CLOSED` swap as a compliance transfer should use its reason.
Display each withdrawal's role, state and amount independently.
