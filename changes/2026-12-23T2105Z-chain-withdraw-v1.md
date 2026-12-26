---
services:
  - chain.withdraw.v1.WithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A retry of a withdrawal or batch is now always answered by the one its
idempotency key holds. When the outcome is not known, the answer says so, and
says to send the same request again with the same idempotency key.

No code, field or status is added or removed.

## How clients use it

This holds for `CreateTradingWithdraw`, `CreateWalletTradingWithdraw` and
`CreateWalletTradingToFundingBatch`, over ConnectRPC and REST.

- A retry is answered by the withdrawal or batch its idempotency key holds, also
  when a new one would be refused now. For example, a retry of an accepted
  withdrawal returns its `intentId` although the supply of the route is unknown.
- A retry of a batch that is still being accepted answers `CONFLICT`, also after
  `deadline_ts_sec`. It could answer `INVALID_REQUEST`.
- For the first minute after `deadline_ts_sec`, a batch whose key holds nothing
  answers `SERVICE_UNAVAILABLE`, as a single withdrawal does, and
  `INVALID_REQUEST` after that.

For example, the retry of a batch that is still being accepted, on
`/chain.withdraw.v1.WithdrawService/CreateWalletTradingToFundingBatch`:

```json
{
  "code": "aborted",
  "message": "The withdrawal or batch under this idempotency key is still being processed, and its outcome is not known yet. Send the same request again with the same idempotency key, never with a new one.",
  "details": [
    {
      "type": "chain.withdraw.v1.ErrorDetail",
      "debug": { "code": "ERROR_CODE_CONFLICT" }
    }
  ]
}
```

The descriptions of these codes now say what to do with a withdrawal or batch:

| Code | What to do |
| --- | --- |
| `CONFLICT` | It is still being processed. Send the same request again with the same idempotency key, never with a new one |
| `ACCOUNT_SHARD_UNAVAILABLE`, `CAPITAL_VIEW_UNAVAILABLE`, `FEE_UNAVAILABLE`, `SUPPLY_UNAVAILABLE`, `STEP_UP_UNAVAILABLE`, `DESTINATION_VALIDATION_UNAVAILABLE` | This attempt reserved nothing. An earlier one with the same key may have. Send the same request again later with the same idempotency key, never with a new one |
| `RATE_LIMIT_EXCEEDED` | The same, after a wait |
| `FUNDS_LOCK_CONFLICT`, for a single withdrawal | Send the same request again with the same idempotency key, never with a new one |

`SUPPLY_UNAVAILABLE` no longer says that nothing was reserved.

A refused sign-in, permission, subaccount, wallet binding or API-key binding says
nothing about an earlier attempt. The withdrawal may have been accepted before
the caller lost its access. Do not send another one, with this or another login
or API key, until you know what became of the first.

## Migration

None for a client that already repeats a withdrawal with the same bytes and the
same idempotency key until it has an answer. A client that sends a new withdrawal
on one of the codes in the table must send the same request again instead.
