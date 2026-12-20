---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`GetBrokerStats` now shows the broker and affiliate earnings on every
route. The existing `fees` total still includes all fee shares. The new
shares exclude service fees and referral commissions.

`PayoutConversion.skip_reason` now documents three more possible reasons,
`conversion_not_planned`, `source_cap_exceeded` and `reserve_input_mismatch`.
New values may be added. Treat any unknown value as a generic reason.

## How clients use it

Request the `ROUTE` breakdown to see the split. Omitting the breakdown
returns only totals.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/GetBrokerStats
Content-Type: application/json

{"broker":"acme","groupBy":"DAY","startTime":"2026-11-01T00:00:00Z","endTime":"2026-11-02T00:00:00Z","breakdown":"ROUTE"}
```

```http
GET /v1/quickswap/brokers/acme/stats?groupBy=DAY&startTime=2026-11-01T00:00:00Z&endTime=2026-11-02T00:00:00Z&breakdown=ROUTE
```

The window includes the start and excludes the end. Use up to 7 days for
`HOUR`, 366 days for `DAY` or 3660 days for `MONTH`. The unpaged response
starts with totals, then lists routes by descending deposited USD, with
ties ordered by source and destination identifiers.

Routes count fees on swaps created in the window. Totals count fees
charged in the window, so the sum across routes can differ. For earnings
during a period, use `GetFeeTotals` or the totals series. The `others`
series omits all four earnings fields. Sum individual routes instead,
including those outside the first ten.

Read `brokerFees` and `affiliateFees` in the same order as `assetIds`.
Like `fees`, each amount is a U128 in base units with 18 decimals.
Divide `brokerFeesUsdQ4` and `affiliateFeesUsdQ4` by 10,000 for the
route's earnings in USD over the window. Unvalued fees still count in
`brokerFees` or `affiliateFees` but add zero USD. Zero USD does not mean
no fee.

## Migration

None required. The fields are additive and existing totals are unchanged.
