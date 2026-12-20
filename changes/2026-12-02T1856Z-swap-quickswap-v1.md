---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

On a same-asset bridge, a larger deposit can now yield the same or a larger expected payout for fixed route and fee terms. The bridge rounds the combined fee down once at the credited asset’s platform precision. It allocates that total to the service first, then the broker, then each affiliate in the order its `AFFILIATE` line appears in `fees`. A referral commission appears as `REFERRAL` in the affiliate slot. For a credit of 9,999 platform units at 2, 3 and 1 basis points, the three charges are 1, 3 and 1 units.

## How clients use it

Request a quote with `POST /v1/quickswaps:quote` or `/swap.quickswap.v1.QuickSwapService/QuoteQuickSwap`. For example, on an 18-decimal source route:

```json
{
  "terms": {
    "sourceZippedAssetId": 2,
    "destinationZippedAssetId": 6,
    "basis": "SOURCE_AMOUNT",
    "amount": {"baseUnits": "4079000000000000", "decimals": 18},
    "protection": {"maxSlippageBps": 50},
    "execution": {"market": {}}
  },
  "brokerBps": 3
}
```

Use the route IDs and source token decimals for your network. Read each returned fee using its own `amount.decimals`. A bridge fee is displayed in destination token units, rounded up if those units cannot represent the charge exactly.

## Migration

Clients that calculate their own fee breakdown should reconcile against the amounts in `fees`, preserving the returned line order. The quote omits zero charges.
