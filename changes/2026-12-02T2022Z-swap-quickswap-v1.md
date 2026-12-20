---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

Same-asset bridge quotes carry the exact deposit credit less the fees into
the destination. Bridge fees still use whole platform units. At fixed fees
an additional 456789000000 wei on an 18-decimal ETH bridge increases the
quoted output by those 456789000000 wei. Crossing a fee step can lower the
output of a slightly larger deposit.

## How clients use it

Call `POST /v1/quickswaps:quote` or
`/swap.quickswap.v1.QuickSwapService/QuoteQuickSwap` using route token units.

```json
{
  "terms": {
    "sourceZippedAssetId": 2, "destinationZippedAssetId": 6,
    "basis": "SOURCE_AMOUNT",
    "amount": {"baseUnits": "3123456789000000", "decimals": 18},
    "protection": {"maxSlippageBps": 50}, "execution": {"market": {}}
  },
  "brokerBps": 20
}
```

For `DESTINATION_AMOUNT` use the returned deposit. At the quoted network
fees, that amount and every larger deposit settle at or above the target.
The minimum deposit also covers later fee steps at the withdrawal minimum.

## Migration

Clients that search individual deposits assuming monotone output must switch
to the returned destination quote. A deposit can reach a target and a slightly
larger one can miss it. Clients computing bridge estimates locally should
floor only the fee basis to platform precision, subtract charges from the
full credit, floor to destination units, and subtract the withdrawal network
fee.
