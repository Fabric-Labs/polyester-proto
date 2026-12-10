---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapExplorerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The QuickSwap contract now matches what the API does. No message, field or
enum value changes.

- `QuickSwap.deposits` and `QuickSwap.withdrawals` are now bounded as
  documented: each lists at most 50 entries, oldest first, and
  `deposits_truncated` or `withdrawals_truncated` is `true` when more exist.
  Before, both lists were returned whole and both flags were always `false`.
  `withdrawals` is now ordered explicitly: oldest first by when each
  withdrawal was created, then by role (`WithdrawalRole` value), then by
  `deposit_index`. Before, a superseded deposit's return could be listed
  after a newer payout.
  `delivered_value_usd` still reflects every withdrawal. When
  `deposits_truncated` is `true`, a withdrawal's `deposit_index` can be 50 or
  more and name a deposit that is not listed. The source reconciliation
  described on `ExecutionProgress` applies only when both flags are `false`.
- `QuoteQuickSwap` lists `REFUND_ADDRESS_INVALID` among its errors. It already
  returned it, as `INVALID_ARGUMENT`, when a supplied `refund_zipped_asset_id`
  is not a withdraw route, on any route, or, on a route with an intermediate
  asset, is not a route of that asset. `REFUND_ADDRESS_REQUIRED`
  is returned by `CreateQuickSwap` only; a quote reports a route that needs a
  refund address with a non-zero `intermediate_asset_id`.
- `WithdrawalState`: `FAILED` is not final. A failed withdrawal of the
  consuming deposit's funds holds the QuickSwap (`HELD`, `WITHDRAWAL_FAILED`);
  when support sends it again, it moves back to `QUEUED` and progresses from
  there, or becomes `NOT_SENT` when what is left to pay is below the
  withdrawal minimum. A failed `RETURN` of another deposit leaves the status
  as it is, `COMPLETED` for example.
- `ErrorCode.STATS_INCOMPLETE` is returned only by
  `QuickSwapExplorerService.GetQuickSwapStats`, when a completed QuickSwap in
  the window lacks its deposited or delivered amount, or reports an asset's
  amount in decimals other than the window's other QuickSwaps in that asset.
- `BrokerKey.label`: a key created by rotation keeps the label of the key it
  replaced. `RotateKeyResponse.previous_key` has `expires_at` set to the end
  of its overlap, or, when `overlap_seconds` was 0, `revoked_at` set and
  `active` false.

## How clients use it

Read the truncation flags with the lists:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Authorization: Bearer <broker API key>' \
  -H 'Content-Type: application/json' \
  -d '{"swapId": "<swap id>"}'
# The response's quickSwap carries deposits and withdrawals (at most 50 each,
# oldest first; withdrawals created at the same time by role, then
# depositIndex) and depositsTruncated and withdrawalsTruncated.
```

`QuoteQuickSwap` refuses a supplied `refundZippedAssetId` that is not a
withdraw route, or on a two-leg route not a route of its intermediate asset,
with `INVALID_ARGUMENT` and an `ErrorDetail` whose `code` is
`REFUND_ADDRESS_INVALID`.

## Migration

None for clients that follow the documented contract. A client that read
more than 50 deposits or withdrawals of one QuickSwap now receives the first
50 and the matching truncation flag set; it should check the flag before
treating either list as complete. A client that relied on the previous
withdrawal order should read the documented one. A client that treated a
`FAILED` withdrawal as final should keep following the QuickSwap until the
withdrawal is `FINALIZED` or `NOT_SENT`, and should not assume a `FAILED`
withdrawal means the QuickSwap is `HELD`.
