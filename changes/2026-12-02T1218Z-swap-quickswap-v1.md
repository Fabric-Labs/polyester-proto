---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Quick Swap now documents how to read a quoted service or broker fee. A trading
quote estimates the fee at the quoted prices and rounds it up. Each fill is
charged on the amount actually received, rounded down. On a same-asset bridge,
each payout charge is its rate applied to the credited deposit, rounded down
to the asset's platform precision. The quote displays that charge in
destination token units, rounding up if needed. The displayed fee equals the
charge for the same credited amount and fee terms when the destination token
can express it exactly. A different deposit or deposit network fee changes
the credit.

## How clients use it

Call `POST /v1/quickswaps:quote` or the ConnectRPC method
`/swap.quickswap.v1.QuickSwapService/QuoteQuickSwap`. For example:

```json
{
  "terms": {
    "sourceZippedAssetId": 8,
    "destinationZippedAssetId": 5,
    "basis": "SOURCE_AMOUNT",
    "amount": {"baseUnits": "30003457000000000000", "decimals": 18},
    "protection": {"maxSlippageBps": 50},
    "execution": {"market": {}}
  },
  "brokerBps": 20
}
```

Use the route IDs and token decimals for your network. For a bridge credit of
29.883457 USDT at six decimal places, a 5 bps service fee is 0.014941 USDT
and a 20 bps broker fee is 0.059766 USDT. Read each returned fee's
`amount.baseUnits` with its own `amount.decimals`; a nine-decimal destination
can express either charge exactly. At a five-decimal destination, the quote
would display the 0.014941 USDT service charge as 0.01495 USDT.

## Migration

None. Existing requests, responses and charges are unchanged.
