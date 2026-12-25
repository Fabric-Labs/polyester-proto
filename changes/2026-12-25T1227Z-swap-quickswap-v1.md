---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A QuickSwap can be terminal while its deposit address is still in
`REFUND_MODE`. The scheduled `addressRetiresAt` can pass before the address
retires. A further deposit in `REFUND_MODE` never executes and may be
returned or held.

## How clients use it

Read the QuickSwap with the idempotency key used to create it. For example,
use REST `GET /v1/quickswaps:lookup?idempotencyKey=order-123` or ConnectRPC.

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"idempotencyKey":"order-123"}
```

Poll a non-terminal QuickSwap at most once every five seconds. If it has
a deposit address, keep reading until `depositInstructions.addressState`
is `RETIRED`, even when `isTerminal` is true. Read it again whenever the
user reports another deposit, even after retirement. For a `RETURN_ONLY`
deposit in `REFUND_MODE`, follow `directReturn` for the return status.

## Migration

No request or response format changed. If you stop polling at the scheduled
time, check the address state instead.
