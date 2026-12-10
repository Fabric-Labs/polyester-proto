---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

During scheduled maintenance, withdrawals from Trading are paused: a new
withdrawal is refused before anything is reserved, and a withdrawal that
already exists finishes normally.

Added to `chain.withdraw.v1`:

- `ErrorCode.ERROR_CODE_WITHDRAWALS_PAUSED` (52), REST `WITHDRAWALS_PAUSED`,
  `FAILED_PRECONDITION` / HTTP 400, with the message "Withdrawals are paused
  for scheduled maintenance. Nothing was reserved. Try again once
  maintenance has ended." `CreateTradingWithdraw`,
  `CreateWalletTradingWithdraw` and `CreateWalletTradingToFundingBatch`
  return it for a new request. Nothing was reserved, no withdrawal or batch
  exists, and nothing is stored under the idempotency key.
- A retry of a withdrawal or batch that already exists is not refused: it
  returns that withdrawal or batch, as before. Reads and
  `ValidateWithdrawDestination` never return the code.

Documented as a new value of an existing string field: an auto-withdraw
step (`AutoWithdrawStep.reason`) and a QuickSwap broker payout step can be
skipped with the reason `withdrawals_paused`. The funds stay on the account
or in the vault, and a later run pays them; a broker payout run with only
such steps is `PAYOUT_ROLLED_OVER`.

## How clients use it

```http
POST /chain.withdraw.v1.WithdrawService/CreateWalletTradingWithdraw
```

answers, while withdrawals are paused:

```json
{
  "code": "failed_precondition",
  "message": "Withdrawals are paused for scheduled maintenance. Nothing was reserved. Try again once maintenance has ended.",
  "details": [{"type": "chain.withdraw.v1.ErrorDetail", "debug": {"code": "ERROR_CODE_WITHDRAWALS_PAUSED"}}]
}
```

The REST routes (`POST /v1/chain/trading-withdraws`,
`POST /v1/chain/trading-withdraws:wallet`,
`POST /v1/chain/trading-withdraws:wallet-batch`) answer HTTP 400 with the
problem `code` `WITHDRAWALS_PAUSED`.

To retry once maintenance has ended, keep the same idempotency key: nothing
is stored under it, so the retry is handled as a new request. A signed
request is accepted only before its `deadline_ts_sec`, at most 15 minutes
ahead, and maintenance can last longer: when the signed deadline has
passed, sign the same request again with a fresh deadline and the same
idempotency key. A withdrawal or batch that needs a fresh step-up needs one
for the retry too, unless its step-up was consumed by a request that was
stored.

## Migration

None: one enum value is added. A client that treats the withdraw
`ErrorCode` as a closed set should accept it and show the message with a
"try again later" action, keeping the idempotency key for the retry and
signing again with a fresh deadline once the signed one has passed. A client that does not know the code sees `FAILED_PRECONDITION`,
as for a suspended route.
