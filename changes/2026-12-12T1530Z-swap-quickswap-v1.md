---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Broker and referral stats include the number of funded QuickSwaps in each series and per creation bucket. A QuickSwap is funded for these stats when its credited deposit was taken into execution. Deposits detected, held or returned before execution are outside this count.

Deposit, payout and fee USD totals each include their own valuation coverage. The window counts and bucket columns tell you how many amounts have a USD value and how many lack one.

## How clients use it

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/GetBrokerStats
Content-Type: application/json

{"broker":"acme","groupBy":"DAY","startTime":"2026-11-01T00:00:00Z","endTime":"2026-11-08T00:00:00Z","breakdown":"VAULT"}
```

For REST, use `GET /v1/quickswap/brokers/acme/stats?groupBy=DAY&startTime=2026-11-01T00:00:00Z&endTime=2026-11-08T00:00:00Z&breakdown=VAULT`. The start is inclusive and the end exclusive. VAULT fee columns group charges into UTC buckets using the charge time, even when the QuickSwap was created before the requested window.

Read `fundedCount` for the whole window and `funded` by bucket. In `depositedUsdCoverage`, `deliveredUsdCoverage` and `feesUsdCoverage`, use `unvaluedCount` to determine whether the matching window USD total covers every amount. Use `unvalued[i]` for bucket i when the series has bucket columns. USD totals are scaled by 10,000. For average deposited USD per funded swap, divide the complete deposited USD total by the funded count when the count is positive.

`/swap.quickswap.v1.QuickSwapReferralService/GetReferralStats` carries the same fields under `stats.series` for referred swaps and referral commissions.

## Migration

None. The response fields are additive. Existing VAULT reports will place charges on their charge date.
