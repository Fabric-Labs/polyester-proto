---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The source reconciliation documented on `ExecutionProgress` has a tighter
rounding bound. Rounding is at least zero and at most one source base unit
per trading leg: one on a direct route, two through an intermediate asset.
The extra base unit previously allowed when a `RETURN` counted is `FINALIZED`
is gone. No field or value changes.

The extra unit covered a withdrawal network fee that was not a whole number
of base units. Bridge network fees are always whole base units of the source
token, so a `FINALIZED` withdrawal's `amount` plus `network_fee` is exactly
what was withdrawn. The rule itself is unchanged:

```text
input_amount = executed_input
               + for each RETURN withdrawal of the consuming deposit:
                 amount + network_fee when FINALIZED, or unsent_amount when NOT_SENT
               + rounding
```

## How clients use it

Read a terminal QuickSwap, over ConnectRPC or REST:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Authorization: Bearer <BROKER_API_KEY>' \
  -H 'Content-Type: application/json' -d '{"swapId": "<swap_id>"}'

curl -sS https://<api-host>/v1/quickswaps/<swap_id> \
  -H 'Authorization: Bearer <BROKER_API_KEY>'
```

The reconciliation applies only when all of these hold:

- `is_terminal` is true and `execution` is present;
- `deposits_truncated` and `withdrawals_truncated` are false, so both lists
  are complete;
- one deposit in `deposits` has `disposition` `ELIGIBLE`. This is the
  consuming deposit. Take its `index`.

If any condition is unmet, skip this reconciliation. For example, skip a
refused order whose deposits are all `RETURN_ONLY`: its returns name those
deposits, not an `ELIGIBLE` one.

When it applies, compute `execution.input_amount` minus
`execution.executed_input` minus, for every `RETURN` in `withdrawals` whose
`deposit_index` equals that `index`, `amount` plus `network_fee` when it is
`FINALIZED`, or `unsent_amount` when it is `NOT_SENT`. All are base units of
the source token; treat an unset `network_fee` as zero. If a `FINALIZED`
`RETURN` counted shows no `amount`, read what it delivered from its flow
(`flow_id`). A `RETURN` whose `deposit_index` names another deposit is left
out: its funds were never part of `input_amount`.

A result from zero up to the number of trading legs (one on a direct route,
two through an intermediate asset) is consistent with rounding, whether or
not a `RETURN` was paid. A larger result is not rounding. The one known cause
is a return sent again after the bridge rejected an earlier attempt: the
network fee kept for the rejected attempt is not shown, and the `RETURN`
listed is the later attempt alone. Nothing in a terminal QuickSwap shows that
a return was sent again, and a kept fee can also fall within the bound.
Contact broker support with the `swap_id` for any result above the bound.

## Migration

None required: no field or value changes. A client that checks the previous
bound (trading legs, plus one for a `FINALIZED` `RETURN`) under the
conditions above keeps accepting every receipt the tighter bound accepts. To
use the tighter guarantee, drop the extra unit for a `FINALIZED` `RETURN`.
