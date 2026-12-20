---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`ExecutionProgress` now documents how a terminal QuickSwap accounts for every
source base unit, so a broker can tell rounding from an outstanding return. No
field or value changes.

The reconciliation applies to a terminal QuickSwap that has `execution` and a
deposit whose `disposition` is `ELIGIBLE`. At most one deposit is ever
`ELIGIBLE`: the consuming deposit, which funded `input_amount`. Its `RETURN`
withdrawals are those whose `deposit_index` is that deposit's `index` in the
same response; there is at most one.

```text
input_amount = executed_input
               + for each RETURN withdrawal of the consuming deposit:
                 amount + network_fee when FINALIZED, or unsent_amount when NOT_SENT
               + rounding
```

Rounding is at least zero and at most one source base unit per trading leg
(one on a direct route, two through an intermediate asset), plus one more when
a `RETURN` counted is `FINALIZED`:

- Orders trade whole order steps at tick prices, so the source amount traded
  can include a fraction of a base unit. `executed_input` rounds it down, and
  the rest of that base unit, which no withdrawal can carry, is kept by
  Polyester with its fees. `executed_input` is now documented as rounded down
  to the token's smallest unit, which it always was.
- A `FINALIZED` withdrawal's `amount` and `network_fee` are each rounded down
  to the token's smallest unit, which they always were. When the network fee
  is not a whole number of base units, their sum is one base unit less than
  what was withdrawn.

Rounding is never owed and never returned. A terminal QuickSwap owes nothing
of `input_amount`: each `RETURN` of the consuming deposit is `FINALIZED` or
`NOT_SENT`. While one is `QUEUED`, `SUBMITTED` or `FAILED`, its funds are still
owed and the QuickSwap is not terminal.

Not covered: if a return had to be sent again after the bridge rejected an
earlier attempt, the network fee kept for the rejected attempt is not shown
and is not part of this rule; that receipt may not reconcile. The `RETURN`
listed is the later attempt alone, `FINALIZED`, or `NOT_SENT` when what was
left to return was below the withdrawal minimum. A terminal QuickSwap does not
show that its return was sent again, and the difference does not show it
either: a kept fee can be larger than the rounding bound or fit within it.

A `RETURN` whose `deposit_index` names another deposit returns that deposit on
its own, for example a deposit that confirmed after another deposit consumed
the QuickSwap. Its funds were never part of `input_amount`, so it is left out
of the reconciliation. It pays that deposit's own credit, rounded down to the
token's smallest unit, and it can still be in progress on a terminal
QuickSwap.

The reconciliation does not apply without an `ELIGIBLE` deposit or without
`execution`, because nothing was traded:

- A deposit that was not accepted is `RETURN_ONLY`: the `RETURN` withdrawal
  that names it returns it, or it is returned directly (`direct_return`).
  `execution` is then absent, or for a TWAP that was refused present with
  `executed_input` zero.
- A bridge trades nothing and has no `execution`: its `DESTINATION` withdrawal
  pays the credited deposit less its fees.

Behavior change: a withdrawal held for review is now listed. When a
withdrawal cannot be completed and is held for review (the QuickSwap is
`HELD` with `WITHDRAWAL_FAILED`), its entry in `withdrawals` stays listed as
`FAILED` instead of disappearing, so funds still owed are always visible.

## How clients use it

Read a terminal QuickSwap and reconcile its source amounts:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Authorization: Bearer <BROKER_API_KEY>' \
  -H 'Content-Type: application/json' -d '{"swapId": "<swap_id>"}'
```

With `is_terminal` true and `execution` present, find the deposit in `deposits`
whose `disposition` is `ELIGIBLE` and take its `index`. If there is none,
nothing was traded and there is nothing to reconcile. Otherwise compute
`execution.input_amount` minus `execution.executed_input` minus, for every
`RETURN` in `withdrawals` with that `deposit_index`, `amount` plus
`network_fee` when it is `FINALIZED`, or `unsent_amount` when it is
`NOT_SENT`. All are base units of the source token; treat an unset
`network_fee` as zero. A result from zero up to the number of trading legs
(one for a direct route, two through an intermediate asset), plus one when a
`RETURN` counted is `FINALIZED`, is consistent with rounding. If a `FINALIZED`
`RETURN` counted shows no `amount`, read what it delivered from its flow
(`flow_id`).

A larger result is not rounding. The one known cause is a return that was sent
again after a rejected attempt, whose kept network fee is not shown. A broker
that polled saw that QuickSwap `HELD` with `WITHDRAWAL_FAILED` and the `RETURN`
`FAILED` before it ended. Contact broker support with the `swap_id`.

Do not look the consuming deposit up through a `DESTINATION` or `REFUND`
withdrawal: an order that filled nothing ends `RETURNED` with `RETURN`
withdrawals only, and its consuming deposit is still `ELIGIBLE`.

## Migration

None required: no field changes. Brokers that expected `executed_input` plus
returns to equal `input_amount` exactly should allow the rounding, and should
count only the consuming deposit's returns. A `HELD` QuickSwap can now list a
`FAILED` withdrawal for a payout held for review, where it previously listed
none for it; treat it as owed and contact broker support with the `swap_id`,
as for any `FAILED` withdrawal.
