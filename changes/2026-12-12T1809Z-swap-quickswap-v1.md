---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The documentation of `StatsValuationCoverage` now states how an amount whose USD mark is zero is counted: it has a USD value, zero, and counts in `valuedCount` and `valued`. Only an amount without a USD mark counts as unvalued. The behavior is unchanged; the reference now says it.

## How clients use it

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/GetBrokerStats
Content-Type: application/json

{"broker":"acme","groupBy":"DAY","startTime":"2026-11-01T00:00:00Z","endTime":"2026-11-08T00:00:00Z"}
```

In `depositedUsdCoverage`, `deliveredUsdCoverage` and `feesUsdCoverage`, a zero `unvaluedCount` means the matching USD total covers every amount, including amounts valued at zero USD. `/swap.quickswap.v1.QuickSwapReferralService/GetReferralStats` reports coverage the same way.

## Migration

None. Only the documentation changed.
