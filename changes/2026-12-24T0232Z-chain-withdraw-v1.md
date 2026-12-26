---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The messages and descriptions of nine error codes told a client to send "a
withdrawal" again. A batch answers some of them too, so they now say to send the
same request again with the same idempotency key.

No code, field or status is added or removed.

## How clients use it

A withdrawal and a batch answer the same message for `ACCOUNT_SHARD_UNAVAILABLE`,
`CONFLICT`, `INTERNAL_ERROR`, `RATE_LIMIT_EXCEEDED`, `SERVICE_UNAVAILABLE`,
`STEP_UP_UNAVAILABLE` and `WITHDRAWAL_NOT_ACCEPTED`. For example, from
`/chain.withdraw.v1.WithdrawService/CreateWalletTradingToFundingBatch`:

```json
{
  "code": "unavailable",
  "message": "The request cannot be served right now, or the outcome of a withdrawal or batch is not known yet. Send the same request again with the same idempotency key, never with a new one.",
  "details": [
    {
      "type": "chain.withdraw.v1.ErrorDetail",
      "debug": { "code": "ERROR_CODE_SERVICE_UNAVAILABLE" }
    }
  ]
}
```

The new wording also applies to `CAPITAL_VIEW_UNAVAILABLE`, `FEE_UNAVAILABLE`,
`SUPPLY_UNAVAILABLE` and `DESTINATION_VALIDATION_UNAVAILABLE`, which only a single
withdrawal answers this way.

A call without an idempotency key, such as reading balances or setting an
auto-withdraw rule, answers `INTERNAL_ERROR` with "The request failed because of
an unexpected server error." and names no key.

## Migration

None. Read the error code, not the message.
