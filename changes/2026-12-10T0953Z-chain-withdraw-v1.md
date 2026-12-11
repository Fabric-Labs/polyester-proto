---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

A conversion rule now lists `sources`. Each source has an asset ID and can set a minimum balance to keep and a maximum sale per run. When the run is sized, it takes the available balance above the minimum, applies the cap, and rounds down to the source asset's precision. Other account activity can change the remaining balance after sizing. An omitted minimum keeps nothing. An omitted maximum allows the full eligible sale. A maximum of zero sells nothing.

## How clients use it

Call `POST /chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRule` with a step-up proof. In this Connect JSON example, the rule pays asset 7 daily, keeps one unit of asset 8 and sells up to a quarter of a unit of asset 8 per run.

```json
{
  "schedule": {"cadence": "DAILY", "minuteOfDay": 30},
  "sweep": {"destinations": [{"target": {
    "assetId": 7, "destinationChainId": "8453",
    "destinationAddress": "0x2222222222222222222222222222222222222222"
  }}]},
  "conversion": {"payoutAssetId": 7, "sources": [{
    "assetId": 8,
    "keepAtLeastE18": {"lo": "1000000000000000000"},
    "maxPerRunE18": {"lo": "250000000000000000"}
  }]}
}
```

List 1 to 32 distinct source IDs and exclude the payout asset. Reads return sources ordered by asset ID. For `PUT /v1/auto-withdraw/rules`, the same source uses `{"assetId":8,"keepAtLeast":"1","maxPerRun":"0.25"}`. Read `PreviewAutoWithdrawRuns` for the expected source sale in `asset.conversion.sell_amount_e18` and the remainder in `asset.held_back_e18`. A skipped conversion retains the full available balance and reports its skip reason. Broker rule reads also return source objects with their limits.

## Migration

1. Regenerate clients and replace each entry in `source_asset_ids` with a `sources` entry containing that asset ID. Omitting both limits preserves the full eligible sale.
2. Update rule editors and broker rule readers to retain optional limits when replacing a rule. Request a fresh step-up proof for the replacement.
3. Display the source sale and remainder from preview separately from expected payout-asset proceeds.
