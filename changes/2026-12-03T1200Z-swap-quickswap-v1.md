---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

QuickSwap create checks destination, return and refund addresses on their respective networks. It refuses known XRP black holes, the EVM zero address, configured EVM token contracts, configured Solana token mints and known Solana programs because a payout to one may be unrecoverable. A Polyester XRP deposit account requires its destination tag in the corresponding memo field.

## How clients use it

Send the recipient's wallet and any tag separately. Quote takes pricing terms. Submit payout addresses to `POST /v1/quickswaps` or to the Connect method below. This example uses illustrative route IDs for an ETH-to-XRP swap and a tagged XRP destination.

```http
POST /swap.quickswap.v1.QuickSwapService/CreateQuickSwap
Content-Type: application/json

{
  "idempotencyKey": "broker:order:123",
  "terms": {
    "sourceZippedAssetId": 3,
    "destinationZippedAssetId": 9,
    "basis": "SOURCE_AMOUNT",
    "amount": {"baseUnits": "250000000000000000", "decimals": 18},
    "protection": {"maxSlippageBps": 50},
    "execution": {"market": {}}
  },
  "destinationAddress": "<recipient XRP classic address>",
  "destinationMemo": "42",
  "returnAddress": "<sender's Ethereum return wallet>"
}
```

Replace the example IDs, addresses and tag with the route IDs from the deposit and withdrawal configuration and the user's payout instructions. A user's tagged Polyester deposit wallet may receive a destination payout. Return and refund targets must be outside Polyester's deposit wallets.

## Migration

If create returns `DESTINATION_ADDRESS_INVALID`, `RETURN_ADDRESS_INVALID` or `REFUND_ADDRESS_INVALID`, prompt the user to correct the named address or memo. If a target becomes ineligible while a deposit address is pending, create returns `ADDRESS_CONFLICT` with the expired swap's ID. Use a corrected target and a new idempotency key.
