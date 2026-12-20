---
services:
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A sweep destination's `keep_at_least_e18` now applies: a payout sends only
what is above it in the balance the payout is calculated from. The account's
other activity between that calculation and the payout, such as trades,
withdrawals and fees, can leave less on the account; nothing calls the amount
kept a guarantee.

- `PreviewAutoWithdrawRuns`: `payable_e18` is the available balance above
  `keep_at_least_e18`, up to `max_amount_e18`, rounded down to whole on-chain
  units. `hold_reason` gains two values and refines two:
  - `below_reserve`: the available balance is not above `keep_at_least_e18`,
    so nothing pays.
  - `keep_at_least`: `keep_at_least_e18` stays, with any part of a whole
    on-chain unit above it.
  - `below_minimum`: what is above `keep_at_least_e18` is below the minimum.
  - `above_max`: what is above `keep_at_least_e18` exceeds `max_amount_e18`.
  - `dust` now appears only on a destination keeping nothing.
- `ListAutoWithdrawRuns`: a step's `amount_e18` is sized the same way, and a
  skipped step's `reason` gains `below_reserve` and `insufficient_balance`
  (less was available when the payout was made than when it was calculated;
  nothing was paid, and the next run calculates again).

## How clients use it

With `keep_at_least_e18` 20, `min_amount_e18` 10 and `max_amount_e18` 500 (in
whole units), a preview reads:

| available | payable | held back | hold_reason |
| --- | --- | --- | --- |
| 15 | 0 | 15 | `below_reserve` |
| 25 | 0 | 25 | `below_minimum` |
| 100 | 80 | 20 | `keep_at_least` |
| 100.5 | 80 | 20.5 | `keep_at_least` |
| 1000 | 500 | 500 | `above_max` |

```http
POST /chain.withdraw.v1.AutoWithdrawService/PreviewAutoWithdrawRuns
{"subaccountId": "0"}
```

REST: `GET /v1/auto-withdraw/previews`; `holdReason` carries the same values.

## Migration

None: the fields and their types are unchanged. A client that shows
`hold_reason` or a step's `reason` should add labels for `below_reserve`,
`keep_at_least` and `insufficient_balance`, and treat an unknown value as a
generic "held" or "skipped".
