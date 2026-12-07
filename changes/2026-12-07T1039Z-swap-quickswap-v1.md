---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The `QuoteFee` description clarifies which amounts a broker can reconcile exactly. For a same-asset bridge with the same credited amount and fee terms, each quoted SERVICE and BROKER amount equals the payout charge. A bridge with a nonzero fee rate returns `QUOTE_UNAVAILABLE` if the destination token has fewer decimals than the asset’s platform precision.

Trading fee lines are estimates at the quoted prices, rounded up for display. Each fill charges each recipient’s rate on the amount actually received, rounded down to 18 decimals.

## How clients use it

Read the swap with `GET /v1/quickswaps/{swap_id}` or the equivalent ConnectRPC request:

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"swapId":"<swap_id>"}
```

Compare only the `SERVICE`, `BROKER`, `AFFILIATE` and `REFERRAL` lines in `quote.fees` with `chargedFees`, using the same precision for both amounts. Reconcile network charges against `Deposit.network_fee` and `Withdrawal.network_fee` (`deposits[].networkFee` and `withdrawals[].networkFee` in JSON).

For example, on a bridge credited with 29.883457 USDT, a 5 bps service fee and 20 bps broker fee are exactly 0.014941 and 0.059767 USDT. The 9-decimal quote shows 14941000 and 59767000 base units.

## Migration

None. This clarification describes existing quote and payout behavior.
