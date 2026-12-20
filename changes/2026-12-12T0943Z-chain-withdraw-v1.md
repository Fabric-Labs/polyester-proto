---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
  - transfer.v1.InternalTransferService
  - transfer.v1.DustConversionService
kind: added
breaking: false
wire_compatible: true
---

## What and why

Withdrawals and internal transfers gain the error code `ACCOUNT_LIQUIDATING` (`chain.withdraw.v1.ErrorCode` 89, `transfer.v1.ErrorCode` 42). While an account is being liquidated, no collateral can leave it: a withdrawal, a transfer out, a batch leg or a dust conversion from that account is refused with this code and moves nothing. Until now the same refusal carried the generic `FAILED_PRECONDITION` code, which a client could not tell apart from other refused preconditions.

Auto-withdraw gains the step reason `account_liquidating`: a payout due while the account is being liquidated is skipped, nothing is paid, and the rule keeps running.

## How clients use it

The code arrives with the ConnectRPC status `FAILED_PRECONDITION`, in the error detail and in the REST problem's `code`. Nothing changes in any request.

```text
POST /v1/chain/trading-withdraws
/chain.withdraw.v1.WithdrawService/CreateTradingWithdraw
/transfer.v1.InternalTransferService/CreateInternalTransfer
/transfer.v1.InternalTransferService/BatchCreateInternalTransfers
/transfer.v1.DustConversionService/CreateDustConversion
```

```json
{"code": "failed_precondition", "message": "the account is being liquidated: withdrawals resume once the liquidation has ended", "details": [{"type": "chain.withdraw.v1.ErrorDetail", "debug": {"code": "ERROR_CODE_ACCOUNT_LIQUIDATING"}}]}
```

- Do not retry the same request while the liquidation runs: it is refused again. Send it once the liquidation has ended.
- An atomic batch with a liquidating source is refused at once, whole: the legs of that source carry `ACCOUNT_LIQUIDATING` in `error_code`, and every other leg has status `LEG_NOT_MOVED` with no error code.
- A dust conversion from a liquidating account is refused with `ACCOUNT_LIQUIDATING` as its `refusal_code`; quote again afterwards.
- In `ListAutoWithdrawRuns` and `GetAutoWithdrawRun`, a step skipped for this cause has state skipped and `reason` `account_liquidating`. The next run calculates the payout again.

## Migration

None: the values are new. A client that branches on error codes adds `ACCOUNT_LIQUIDATING` beside `FAILED_PRECONDITION` where it handled a refused withdrawal or transfer. A client built on the previous contract reads the new code as an unknown enum value with the unchanged `FAILED_PRECONDITION` status.
