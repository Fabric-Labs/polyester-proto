---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

The withdrawal error code `ERROR_CODE_WITHDRAWALS_PAUSED` (52) is removed,
together with the `withdrawals_paused` reason of an auto-withdraw step and of
a vault auto-withdraw rollover. Withdrawals from Trading are no longer paused
for scheduled maintenance, so no withdrawal, auto-withdraw payout or vault
payout is refused or skipped with them.

## How clients use it

Nothing new to call. `POST /v1/chain/trading-withdraws`
(`/chain.withdraw.v1.WithdrawService/CreateTradingWithdraw`) and the other
withdrawal requests never answer `ERROR_CODE_WITHDRAWALS_PAUSED`. The
auto-withdraw run history (`GET /v1/auto-withdraw/runs`,
`/chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawRuns`) and the
vault auto-withdraw activity of `swap.quickswap.v1.QuickSwapBrokerService`
never report a step or rollover with reason `withdrawals_paused`.

Error handling that waited out the pause has nothing left to match:

```ts
// Remove: a withdrawal is never refused with this code any more.
if (detail.code === ErrorCode.WITHDRAWALS_PAUSED) {
  return retryAfterMaintenance(request);
}
```

## Migration

1. Remove any handling of `ERROR_CODE_WITHDRAWALS_PAUSED` and of the value
   52 from withdrawal error handling. A client that keeps a switch over the
   error codes compiles against the new SDK only once that case is gone.
2. Remove `withdrawals_paused` from any list of known auto-withdraw step or
   rollover reasons. The reason is a string, so nothing fails to decode, but
   it is never sent again.
