---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

When writing an auto-withdraw rule over REST, an explicit `"0"` has the same
effect as omitting the sweep's USD minimum or a destination's keep-at-least
amount. The broker activity reference now includes vault auto-withdraw rule
changes and default deposit destination changes.

## How clients use it

In a `PUT /v1/auto-withdraw/rules` request, set `sweep.minUsdValue` to
`"0"` for no USD minimum. Set a destination's `keepAtLeast` to `"0"`
to keep none of that asset when calculating the payout. Positive values are
in whole USD and whole asset units respectively. ConnectRPC callers of
`/chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRule` can omit
`minUsdValueE18` and `keepAtLeastE18` for the same result.

```http
PUT /v1/auto-withdraw/rules
{
  "expectedVersion": 0,
  "schedule": {"cadence": "DAILY", "minuteOfDay": 30},
  "sweep": {
    "minUsdValue": "0",
    "destinations": [{
      "target": {"assetId": 7, "destinationChainId": "8453", "destinationAddress": "0x2222222222222222222222222222222222222222"},
      "minAmount": "1", "maxAmount": "12", "keepAtLeast": "0"
    }]
  }
}
```

An Owner, Admin or Finance member can read the activity with
`GET /v1/quickswap/brokers/acme/activity` or the equivalent ConnectRPC call.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListBrokerActivity
{"broker":"acme","limit":50}
```

Events are newest first. The default page size is 50 and the maximum is
200. Pass `nextPageToken` as `pageToken` with the same filters to continue.

## Migration

Existing clients can continue omitting the two amounts. Clients that pad
either REST amount past 40 characters must trim leading zeros or trailing
fractional zeros to fit. Every supported amount fits within 40 characters.
