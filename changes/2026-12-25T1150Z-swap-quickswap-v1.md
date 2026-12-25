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

QuickSwap now documents how to read referral totals when the credit list
is truncated and how each leg earns commission. The broker receives the
requested broker rate less the referral discount and commission. The
partner's commission appears separately as `REFERRAL`.

## How clients use it

With the partner's session, pass a `swapId` from `ListReferredQuickSwaps`
to this ConnectRPC method.

```http
POST /swap.quickswap.v1.QuickSwapReferralService/GetReferredQuickSwap
Content-Type: application/json

{"swapId":"123456789"}
```

Read `quickSwap.commission` for the total per asset in base units with
18 decimals. `breakdown.credited` lists the oldest 100 credits at most.
When `creditedTruncated` is true, the list omits later credits.

On a two-leg route with 6 basis points per leg, `quickSwap.commissionBps`
shows 12. Each leg earns 6 basis points on what it receives. A bridge
uses the bridge rate on the credited deposit.

## Migration

None. Only the descriptions changed. Requests, responses and fee calculations
are unchanged.
