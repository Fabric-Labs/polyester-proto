---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapExplorerService
  - swap.quickswap.v1.QuickSwapService
kind: added
breaking: false
wire_compatible: true
---

## What and why

Two read responses gain fields so a list row can show what the detail view
shows, and every token amount can be paired with a USD value on the same fee
basis. No existing field changes meaning.

`QuickSwapSummary` (`QuickSwapBrokerService.ListQuickSwaps`):

- `terminal_at`: when the QuickSwap became terminal, as `QuickSwap.terminal_at`;
  unset while not terminal. Unlike `updated_at`, a later change to a terminal
  QuickSwap, such as its USD values being set, never moves it, so
  `terminal_at - created_at` is how long the QuickSwap took.
- `deposited_zipped_asset_id`, `deposited_amount`, `deposit_network_fee`: the
  deposit the QuickSwap took, as its `Deposit` in `GetQuickSwap`: the asset and
  network it arrived in (which differs from `terms.source_zipped_asset_id` for a
  wrong-asset deposit), the amount before the deposit network fee, and that fee.
  Zero or unset while no deposit has been taken. Other deposits, returned
  directly or held, are only listed by `GetQuickSwap`.

`ExplorerQuickSwap` (`QuickSwapExplorerService.ListCompletedQuickSwaps` and
`GetCompletedQuickSwap`):

- `deposit_network_fee`: the network fee withheld from the deposit, in source
  token units.
- `withdrawal_network_fee`: the network fee withheld from the destination
  payout, in destination token units, totalled over the payouts
  `destination_amount` totals.
- `destination_valued_amount`: the amount `destination_value_usd` values, in
  destination token units, rounded down: the destination payout amount before
  the withdrawal network fee at the time the USD value was recorded. Unset
  when `destination_value_usd` is, and for QuickSwaps valued before this field
  existed.

The two fees are on-chain network fees. The Explorer still shows no service,
broker, affiliate or referral fee.

The comments of `QuickSwap`, `QuickSwapSummary`, `ExplorerQuickSwap` and the
Explorer statistics now state each amount's fee basis:

- `source_amount`, `Deposit.amount` and `deposited_amount` are before the
  deposit network fee; `deposited_value_usd` and `source_value_usd` value the
  deposit after it.
- `destination_amount` and `Withdrawal.amount` are after the withdrawal network
  fee; `delivered_value_usd` and `destination_value_usd` value the payout before
  it, at the payout amount when the value was recorded. The earlier
  `delivered_value_usd` comment called this "the DESTINATION withdrawal's
  amount", which is after the fee: it usually values `Withdrawal.amount` plus
  `Withdrawal.network_fee`, up to rounding.
- A USD value is fixed when it is recorded and never repriced. A payout that
  did not pay and was sent again for another amount before the value was
  recorded is valued at its new amount. Only one sent again after the value was
  recorded differs: `delivered_value_usd` and `destination_value_usd` keep the
  value of the earlier amount, so `destination_amount + withdrawal_network_fee`
  no longer states what they value; `destination_valued_amount` does.

## How clients use it

Pair each amount with the USD value on its basis:

- deposit: `source_amount - deposit_network_fee` is what `source_value_usd`
  values, rounded down to the token's smallest unit (`deposited_amount -
  deposit_network_fee` for `deposited_value_usd`);
- delivery: `destination_valued_amount` is what `destination_value_usd`
  values.

When `destination_value_usd` is set but `destination_valued_amount` is not, as
for QuickSwaps valued before this field existed, the amount it values is
unknown. Do not pair that historical USD value with
`destination_amount + withdrawal_network_fee` or any other amount, and do not
derive a fee from it: show the USD value on its own, or not at all, in a
same-basis view.

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapExplorerService/GetCompletedQuickSwap \
  -H 'Content-Type: application/json' -d '{"swapId": "<swap_id>"}'
# {"quickSwap": {..., "sourceAmount": {"baseUnits": "10002100", "decimals": 6},
#   "depositNetworkFee": {"baseUnits": "2100", "decimals": 6},
#   "destinationAmount": {"baseUnits": "9280000", "decimals": 6},
#   "withdrawalNetworkFee": {"baseUnits": "720000", "decimals": 6},
#   "destinationValuedAmount": {"baseUnits": "10000000", "decimals": 6}, ...}}

curl -sS 'https://<api-host>/v1/quickswap/brokers/<broker>/quickswaps?limit=50'
# {"quickSwaps": [{..., "terminalAt": "2026-12-04T13:00:00Z",
#   "depositedZippedAssetId": 3,
#   "depositedAmount": {"baseUnits": "5000000", "decimals": 6},
#   "depositNetworkFee": {"baseUnits": "720000", "decimals": 6}, ...}]}
```

A fee is zero when none was charged and unset when it was not recorded.
`withdrawal_network_fee` is unset when any delivering payout's fee was not
recorded, never a partial total. `deposited_amount` is unset while
`deposited_zipped_asset_id` is zero.

## Migration

None: the fields are new, and existing fields keep their values and meaning.
A client that subtracted or added network fees from `GetQuickSwap` to pair a
list row's amounts can read them from the row instead.
