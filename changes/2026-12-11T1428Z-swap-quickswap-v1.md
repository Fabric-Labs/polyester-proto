---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapExplorerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

A funded QuickSwap interrupted by a scheduled environment reset ends with status `CLOSED` and reason `ENVIRONMENT_RESET`. Any funds received stay on the account for recovery.

Explorer statistics count only QuickSwaps created after the most recent environment reset, including when comparing with the previous window.

## How clients use it

Read the retained swap by its original idempotency key.

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"idempotencyKey":"order-123"}
```

REST clients can use `GET /v1/quickswaps/{swap_id}` with the original public swap ID. Display the reason with the terminal status and stop polling the swap for settlement.

## Migration

None. The reason is an additive enum value.
