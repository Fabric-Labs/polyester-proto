---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A devnet reset can retire the deposit address of an unfunded QuickSwap before
its scheduled funding deadline. The swap remains readable as `EXPIRED` with
reason `FUNDING_WINDOW_ENDED`. In that case `terminal_at` is the reset time.
`funding_expires_at` and `address_retires_at` keep their scheduled values,
and `address_state` is `RETIRED`.

## How clients use it

Read the original swap using the broker key that owns it. For example, look
it up by its creation key over ConnectRPC:

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"idempotencyKey":"checkout-42"}
```

Over REST, use `GET /v1/quickswaps/{swap_id}` with the ID returned at
creation. Display `terminal_at` as the actual expiry time. For a later
deposit recorded as `RETURN_ONLY`, read its `direct_return` for the return
status and confirmed transaction hash.

## Migration

Existing clients can continue using the same requests, fields, and enum values.
