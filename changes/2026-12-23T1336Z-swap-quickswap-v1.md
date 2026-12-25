---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

This corrects the December 12 guidance for `BrokerStatsSeries.fundedCount`.
A QuickSwap counts once its credited deposit is taken in for execution, even
if the deposit is later found ineligible and returned without a trade. A
deposit held for review before credit does not count.

## How clients use it

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/GetBrokerStats
Content-Type: application/json

{"broker":"acme","groupBy":"HOUR","startTime":"2026-12-23T12:00:00Z","endTime":"2026-12-23T14:00:00Z"}
```

For REST, use `GET /v1/quickswap/brokers/acme/stats?groupBy=HOUR&startTime=2026-12-23T12:00:00Z&endTime=2026-12-23T14:00:00Z`.
Read `fundedCount` for QuickSwaps created from the inclusive start to the
exclusive end and `funded` for each UTC creation bucket. For example, two
completed swaps and two funded swaps returned without trading give a
`fundedCount` of four.

For referred QuickSwaps, send the same body without `broker` to
`POST /swap.quickswap.v1.QuickSwapReferralService/GetReferralStats` and read
`stats.series`. Both calls allow up to 7 days for hourly buckets.

## Migration

None. Only the documentation changed.
