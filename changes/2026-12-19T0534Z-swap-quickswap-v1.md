---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Documentation only. No field, enum value, RPC or behavior changes. The
QuickSwap reference now states three existing rules more precisely.

- `QuickSwapStatus`: `COMPLETED`, `REFUNDED` and `RETURNED` mean that every
  withdrawal of the QuickSwap's own funds is final. A `RETURN` withdrawal of
  another deposit, for example one that confirmed after another deposit
  funded the QuickSwap, can still be live on a QuickSwap in one of these
  statuses.
- `ErrorCode`: `DESTINATION_ADDRESS_INVALID`, `RETURN_ADDRESS_INVALID` and
  `REFUND_ADDRESS_INVALID` now list the Bitcoin Cash rule. A Bitcoin Cash
  address must use the legacy form. A CashAddr address starting with `q` or
  `p`, in either case, is refused.
- Payout rules: a broker vault can have several payout rules. The
  `FINANCE` member role, `Payout` and `ALLOWLIST_DESTINATION_IN_USE`
  descriptions now say so. `ALLOWLIST_DESTINATION_IN_USE` refuses removing a
  destination that any of the vault's payout rules pays.

## How clients use it

Nothing changes in the calls. To tell whether a QuickSwap still has a
payment in progress, read its withdrawals, not only its status:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <broker-api-key>' \
  -d '{"swapId": "<swap-id>"}'
curl -sS 'https://<api-host>/v1/quickswaps/<swap-id>' \
  -H 'Authorization: Bearer <broker-api-key>'
```

On a `COMPLETED`, `REFUNDED` or `RETURNED` QuickSwap, a `RETURN` withdrawal
of another deposit can still be `QUEUED`, `SUBMITTED` or `FAILED`.

## Migration

None: the contract and its behavior are unchanged.
