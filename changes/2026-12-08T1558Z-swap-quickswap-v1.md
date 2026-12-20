---
services:
  - swap.quickswap.v1.QuickSwapService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`swap.quickswap.v1.ErrorCode` gains `MIN_AMOUNT_OUT_BELOW_ROUTE_MINIMUM` (60),
and `ErrorDetail` gains `field` (5), `route_minimum_amount_out` (6) and
`destination_zipped_asset_id` (7).

A `Protection.min_amount_out` must be at least the route's minimum output:
the destination network's minimum withdrawal less its withdrawal network fee,
at least one unit, and on a route that trades, at least what fills the
smallest order each market of the route accepts. Below it no deposit can be
paid out. Until now such a request answered the generic `AMOUNT_OUT_OF_RANGE`
without any limit, so an integration could not tell what to correct.

`QuoteQuickSwap` and `CreateQuickSwap` now answer
`MIN_AMOUNT_OUT_BELOW_ROUTE_MINIMUM`, Connect code `INVALID_ARGUMENT` (REST
`400`), with `field` set to `terms.protection.minAmountOut` and, when the
minimum is exact, the smallest `min_amount_out` the route currently accepts
in destination token units (`route_minimum_amount_out`) with its
`destination_zipped_asset_id`. The error carries no minimum for a TWAP of
more than one slice, whose slices each need the markets' minimums on their
share of the output, which depends on how the deposit splits, or for a route
that trades into a destination token of more than 18 decimals, where it also
depends on the deposit. Nothing is bound to the idempotency key.

A `min_amount_out` that is also above the expected output still answers
`PROTECTION_UNACHIEVABLE`. On a route with more than one intermediate asset
the answer does not depend on their order: a refusal that keeps the
`min_amount_out` answers first (`AMOUNT_OUT_OF_RANGE` with deposit limits,
or `PROTECTION_UNACHIEVABLE`), then `MIN_AMOUNT_OUT_BELOW_ROUTE_MINIMUM` with
the smallest minimum of the intermediate assets refused only for it, then
`PROTECTION_UNACHIEVABLE`.

`AMOUNT_OUT_OF_RANGE` keeps its meaning and its `min_deposit_amount` and
`max_deposit_amount` for a deposit outside the route's limits. A zero
`min_amount_out` is still refused by request validation (`INVALID_ARGUMENT`
without an error code).

## How clients use it

Read the minimum from the error and repeat the request with at least it:

```bash
curl -sS https://<api-host>/v1/quickswaps:quote \
  -H 'Content-Type: application/json' -H 'Authorization: Bearer <broker-api-key>' \
  -d '{"terms": {"sourceZippedAssetId": 12, "destinationZippedAssetId": 60,
       "basis": "SOURCE_AMOUNT", "amount": {"baseUnits": "10000000", "decimals": 6},
       "protection": {"minAmountOut": {"baseUnits": "239999999999999999", "decimals": 18}},
       "execution": {"market": {}}}}'
```

```json
{
  "type": "https://polyester.dev/problems/min-amount-out-below-route-minimum",
  "title": "Bad Request",
  "status": 400,
  "detail": "min_amount_out is below the route's minimum output; raise it to at least the route minimum in the error details",
  "code": "MIN_AMOUNT_OUT_BELOW_ROUTE_MINIMUM",
  "field": "terms.protection.minAmountOut",
  "routeMinimumAmountOut": {"baseUnits": "240000000000000000", "decimals": 18},
  "destinationZippedAssetId": 60
}
```

ConnectRPC: `/swap.quickswap.v1.QuickSwapService/QuoteQuickSwap` and
`/swap.quickswap.v1.QuickSwapService/CreateQuickSwap` answer `invalid_argument` with a
`swap.quickswap.v1.ErrorDetail` carrying the same values. The minimum moves
with network fees and prices: treat it as guidance, and expect a deposit to
still be checked against the route's limits (`AMOUNT_OUT_OF_RANGE`).

## Migration

None required: the change is additive and wire compatible. A client that
handled this case as `AMOUNT_OUT_OF_RANGE` should handle
`MIN_AMOUNT_OUT_BELOW_ROUTE_MINIMUM` by raising `minAmountOut` to
`routeMinimumAmountOut`, or asking the user to, when it is present, and by
raising it without a hint when it is absent. A client
that does not know the new value still sees `INVALID_ARGUMENT` / `400`.
