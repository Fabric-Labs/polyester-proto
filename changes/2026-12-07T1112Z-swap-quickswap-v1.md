---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapReferralService
  - swap.quickswap.v1.QuickSwapExplorerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`QuickSwap.terminal_at` now always reports when the QuickSwap ended, as a
recorded fact. No field or value is added or removed; the meaning of the
existing timestamp is made exact, and its value changes in two cases.

`terminal_at` is when the last decision that made the status terminal was
taken, never when that decision was observed. For a QuickSwap that ends on its
withdrawals (`COMPLETED`, `REFUNDED`, `RETURNED`) it is the latest of:

- when its execution finished (`execution.finished_at`, when `execution` is
  present);
- when each of those withdrawals became final (`finalized_at`);
- when a queued withdrawal was decided without being sent: left unsent
  (`NOT_SENT`), or removed from `withdrawals` because nothing remained to
  send. That decision can come after the other withdrawals were paid.

The two cases whose value changes:

- **Nothing was sent.** A QuickSwap whose only withdrawals are `NOT_SENT`
  (for example an order that filled nothing, with a return below the
  withdrawal minimum) used to report the time its end was recorded. It now
  reports when it ended: `execution.finished_at`, or the later time its last
  withdrawal was decided `NOT_SENT`. The new value is earlier than the old
  one, usually by seconds.
- **A withdrawal was decided after another was paid.** When one withdrawal
  became final and another was decided later without being sent (`NOT_SENT`,
  or removed because nothing remained to send), `terminal_at` used to
  be the earlier payment, a time at which the QuickSwap was still in
  progress. It is now the later decision.

Everything else is unchanged: with `FUNDING_WINDOW_ENDED` it is
`funding_expires_at`, and a QuickSwap whose withdrawals were all paid ends
when the last one became final.

Two consequences:

- `tx_hash`, `amount` and `network_fee` of a withdrawal can be corrected for
  24 hours after the completion of the QuickSwap was recorded, never less
  than 24 hours after `terminal_at`. The period used to be counted from
  `terminal_at` alone. It starts later, never earlier, when the completion is
  recorded late or its time is learned late, so a correction made shortly
  after the QuickSwap really ended is no longer missed.
  `QuickSwapExplorerService` reports the same `tx_hash` under the same rule
  (`ExplorerWithdrawal.tx_hash`).
- The `RETURN` of a deposit other than the one that funded the QuickSwap
  (`deposit_index`) does not end the QuickSwap and can become final after
  `terminal_at`. Its `tx_hash`, `amount` and `network_fee` are not tied to
  `terminal_at`: they can be corrected only until that return is settled,
  shortly after it becomes final. Its flow (`flow_id`) stays the
  authoritative, latest state.

A withdrawal now becomes `FINALIZED` only once the time it became final is
known, so it always carries `finalized_at`. Until then it stays `SUBMITTED`.

For the consuming deposit, `Deposit.confirmations` and
`required_confirmations` are updated for the same 24 hours, in a new
`version`, and never decrease. Before, they stayed as they were when the
QuickSwap ended.

A deposit other than the consuming one keeps following its source network's
reports, as its `direct_return` already does after `terminal_at`. Those 24
hours do not limit it:

- its `confirmations` never decrease, and can rise in a later `version` even
  after the 24 hours;
- its `required_confirmations` is the value of the most recently received
  report that states one. It is not a maximum: it can change in either
  direction when reports arrive out of order.

`QuickSwapBrokerService` and `QuickSwapReferralService` report the same
`terminal_at` (the referral view rounded down to the minute); lists ordered by
`terminal_at` order by the new value.

## How clients use it

Nothing changes in how the field is read:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Authorization: Bearer <BROKER_API_KEY>' \
  -H 'Content-Type: application/json' -d '{"swapId": "<swap_id>"}'
```

`terminalAt` is an RFC 3339 timestamp, unset while `isTerminal` is false. It
is the same on every read of a terminal QuickSwap. `terminalAt - createdAt` is
how long the QuickSwap took, and for a QuickSwap that ended with nothing sent
it no longer includes the delay until its end was recorded.

## Migration

None required: no field changes, and the value is a timestamp with the same
type and presence. A client that stored `terminal_at` for a QuickSwap that
ended before this change keeps a valid value: a QuickSwap already terminal
keeps the `terminal_at` it has.
