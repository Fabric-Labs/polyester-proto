---
services:
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

`CreateQuickSwap` now refuses a shared Polyester XRP deposit account as a
return or refund address, with or without a tag. A destination on that
account must use the tag of an active user deposit wallet. An unassigned
tag would leave the payment without a recipient or an automatic return.
QuickSwap deposit wallets remain ineligible.

## How clients use it

Send the classic address and the decimal tag separately. Use the same JSON
with REST `POST /v1/quickswaps` or the Connect method below. This example
uses illustrative route IDs for 0.25 ETH to XRP. Replace the IDs, addresses
and tag with the selected routes and the recipient's current instructions.

```http
POST /swap.quickswap.v1.QuickSwapService/CreateQuickSwap
Content-Type: application/json

{
  "idempotencyKey": "order-123",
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
  "returnAddress": "<external Ethereum wallet>"
}
```

## Migration

For `DESTINATION_ADDRESS_INVALID` naming `destination_memo`, ask for the
recipient's active deposit tag. Never guess a tag. For
`RETURN_ADDRESS_INVALID` naming `return_address` or `REFUND_ADDRESS_INVALID`
naming `refund_address`, ask for an external wallet. Changing the tag cannot
make that account eligible. If a pending swap expires with `ADDRESS_CONFLICT`,
use a corrected target and a new idempotency key.
