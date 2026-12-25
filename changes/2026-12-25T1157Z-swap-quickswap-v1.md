---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapExplorerService
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The public REST OpenAPI error schemas for QuickSwapService and QuickSwapBrokerService now declare the optional `violations` array returned on request validation failures. Each item requires a `fieldPath`, the same `ruleId` as ConnectRPC and a human-readable `message`. This lets clients identify the rule without parsing `detail`.

QuickSwap creation refuses configured token contracts on the payout, return and refund networks, including Tron. Auto-withdraw reports `DESTINATION_INVALID` for invalid addresses containing a colon on networks without memos. XRP tag errors still use `DESTINATION_MEMO_INVALID`.

## How clients use it

For example, a leading space makes an affiliate vault label invalid.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/CreateAffiliateVault
Content-Type: application/json

{"broker":"acme","label":" x"}
```

The same request over REST is

```http
POST /v1/quickswap/brokers/acme/vaults
Content-Type: application/json

{"label":" x"}
```

Read `violations` on the HTTP 400 problem when present. Here the first item has `fieldPath` equal to `label` and `ruleId` equal to `string.pattern`. Quote and create use the same format. For example, broker and affiliate fees above 300 basis points in total give `quote_quickswap_request.fees_total` or `create_quickswap_request.fees_total` with an empty field path.

## Migration

None required. The REST field is optional. Existing status, code and detail fields remain available. Use a wallet address for each QuickSwap target.
