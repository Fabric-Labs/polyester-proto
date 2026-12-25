---
services:
  - chain.withdraw.v1.WithdrawService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

`ERROR_CODE_FAILED_PRECONDITION` (40) of `chain.withdraw.v1.ErrorCode` had
opposite meanings: "this withdrawal was not accepted, send a new one" and "this
withdrawal may have moved funds, never send another one". Only the text told
them apart. It is removed. Three codes take its place, each with one thing to do.

A batch that was refused for good could also answer
`ERROR_CODE_SERVICE_UNAVAILABLE`, `ERROR_CODE_INTERNAL_ERROR` or
`ERROR_CODE_ACCOUNT_SHARD_UNAVAILABLE`, which say that the outcome is not known.
It no longer does.

## How clients use it

This holds for `CreateTradingWithdraw`, `CreateWalletTradingWithdraw` and
`CreateWalletTradingToFundingBatch`, over ConnectRPC and REST.

| Code | Number | ConnectRPC | HTTP | What to do |
| --- | --- | --- | --- | --- |
| `WITHDRAWAL_NOT_ACCEPTED` | 91 | `failed_precondition` | 400 | It was not accepted and will not be paid. Send a new request with a new idempotency key. If it is refused again, contact support |
| `WITHDRAWAL_UNRESOLVED` | 92 | `failed_precondition` | 400 | It exists and its funds may have moved. Keep the idempotency key and send no other withdrawal for it. Polyester resolves it |
| `WITHDRAWAL_CAPACITY_EXCEEDED` | 93 | `failed_precondition` | 400 | The amount cannot be paid right now. Nothing was taken. Send a smaller amount, or try later, with a new idempotency key |
| `SERVICE_UNAVAILABLE`, `INTERNAL_ERROR` | 6, 7 | `unavailable`, `internal` | 503, 500 | The outcome is not known. Send the same request again with the same idempotency key, never with a new one |

`CreateWalletTradingToFundingBatch` never answers `WITHDRAWAL_UNRESOLVED`.

A refused batch answers every retry with the same code: `INVALID_REQUEST`,
`INVALID_AMOUNT`, `UNSUPPORTED_LEDGER`, `INTERNAL_RECIPIENT_NOT_WHITELISTED`,
`INSUFFICIENT_FUNDS`, `ACCOUNT_LIQUIDATING` or `WITHDRAWAL_CAPACITY_EXCEEDED`,
with the leg in `field_path`, and `WITHDRAWAL_NOT_ACCEPTED` without a field for
any other cause. Each asks for a new batch with a new idempotency key. The batch
call no longer lists `FUNDS_LOCK_CONFLICT` and `CAPITAL_VIEW_UNAVAILABLE`.

After `WITHDRAWAL_CAPACITY_EXCEEDED`, a single withdrawal is never paid under
the same key. A retry with that key answers `SERVICE_UNAVAILABLE` until the
refused withdrawal is released, then `WITHDRAWAL_NOT_ACCEPTED`. Do not retry
it: send a new withdrawal with a new key.

```json
{
  "code": "failed_precondition",
  "message": "The withdrawal or batch was not accepted and will not be paid. Funds reserved for it are given back. Send a new request with a new idempotency key. If it is refused again, contact support.",
  "details": [
    {
      "type": "chain.withdraw.v1.ErrorDetail",
      "debug": { "code": "ERROR_CODE_WITHDRAWAL_NOT_ACCEPTED" }
    }
  ]
}
```

The codes of an open outcome, such as `CONFLICT` and `SUPPLY_UNAVAILABLE`, and
what a retry answers are in the note of 2026-12-23T2105Z.

Missing chain data on Polyester's side answers `ERROR_CODE_SERVICE_UNAVAILABLE`
with HTTP 503. It answered `ERROR_CODE_FAILED_PRECONDITION` with HTTP 400.

## Migration

1. Replace every use of `ERROR_CODE_FAILED_PRECONDITION` of the withdrawal
   errors, and every comparison of its text, with the three codes above.
2. Offer the user a new withdrawal on `WITHDRAWAL_NOT_ACCEPTED` and
   `WITHDRAWAL_CAPACITY_EXCEEDED`, never on `WITHDRAWAL_UNRESOLVED`,
   `CONFLICT`, `INTERNAL_ERROR`, `RATE_LIMIT_EXCEEDED` or any code that ends in
   `_UNAVAILABLE` with the ConnectRPC code `unavailable`.
3. Keep the idempotency key of a request until it has one of these answers. Use
   the same key for every retry of the same withdrawal.
