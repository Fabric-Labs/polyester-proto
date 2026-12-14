---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`ListPayoutChecks` shows why a vault paid, carried funds forward, deferred a decision or missed a scheduled check. Each row identifies the rule and its version. A run ID links a check to its payout when available.

## How clients use it

Authenticate with the broker's key or a member session. Select one default or affiliate vault.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListPayoutChecks
Content-Type: application/json

{"broker":"acme","vaultAccountId":"123","outcomes":["NO_PAYOUT"],"limit":20}
```

For REST, use `GET /v1/quickswap/brokers/acme/payout-checks?vaultAccountId=acc_D&outcomes=NO_PAYOUT`. Filter by rule, payout or conversion asset, outcomes and UTC slot bounds. Start is inclusive and defaults to the start of coverage. End is exclusive and defaults to now. Rows include all their slots and sort by newest first slot, then newest rule. Consecutive identical hourly decisions can share a row. Check amounts use 18 decimal places.

Use the returned page token with the same caller, broker, vault, filters and bounds. Bounds stay fixed across pages. The default page size is 20 and the maximum is 100. An empty next page token ends the list.

## Migration

None. Existing payout calls keep their contracts.
