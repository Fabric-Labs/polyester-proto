---
services:
  - chain.lifecycle.v1.LifecycleReadService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`ZipperReasonCode` adds `WITHDRAWAL_REJECTED_BEFORE_PAYOUT` (2007)
and `WITHDRAWAL_FAILED_AFTER_DESTINATION_TRANSACTION` (2008). Lifecycle
responses use these values to distinguish a withdrawal rejected before payout
from one that failed after review of a destination transaction. A deposit whose
confirmation wait expired continues to use `DEPOSIT_WAIT_EXPIRED`.

These changes apply when reading existing flows:

- Withdrawals rejected after manual review before payout now return
  `WITHDRAWAL_REJECTED_BEFORE_PAYOUT` instead of `DEPOSIT_WAIT_EXPIRED`.
- For a withdrawal failed after manual review of a destination transaction, the
  bridge records execution status `4` and raw reason `1002`. Lifecycle now
  returns `WITHDRAWAL_FAILED_AFTER_DESTINATION_TRANSACTION` with reason ID
  `withdrawal.execution_failed.after_destination_transaction` instead of
  `withdrawal.execution_failed.under_review`.
- Unrecognized codes for withdrawal execution rejection, withdrawal execution
  failure, and deposit refund failure now return `REJECTION_UNMAPPED` or
  `ERROR_UNMAPPED` where they previously used a validation reason.

## How clients use it

Read the flow's current step for its state and `zipperReason.code` and
`zipperReason.reasonId` for the explanation.

```http
POST /chain.lifecycle.v1.LifecycleReadService/GetFlowById
Content-Type: application/json

{"flowId":"flow_9FhKt32SwvM"}
```

REST clients can use `GET /v1/chain/flows/{flow_id}`. A refund after a
before-payout rejection has step `REFUNDED` and reason ID
`reject.withdrawal.before_payout`. A failure after a destination transaction
has step `FAILED` and reason ID
`withdrawal.execution_failed.after_destination_transaction`.

## Migration

Requests and existing enum definitions are unchanged. Add both values to
any exhaustive reason handling. Update SDKs or clients whose JSON decoder
requires every enum name to be known.
