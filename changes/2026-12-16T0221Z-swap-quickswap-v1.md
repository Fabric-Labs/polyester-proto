---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

When a conversion Swap fails and prevents a vault payout, `ListPayouts` and
`GetPayout` now return `PAYOUT_FAILED` with reason `conversion_failed`.
Previously the payout appeared as `PAYOUT_HELD` without a reason. No withdrawal
was attempted and the balance stays in the vault. The run does not pause
the rule.

## How clients use it

List failed payouts and check each payout's `reason` for `conversion_failed`.
Show the failed conversion without prompting the broker to resume the rule.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListPayouts
Content-Type: application/json

{"broker":"acme","statuses":["PAYOUT_FAILED"]}
```

Results are newest first by scheduled time. The default page size is 50
and the maximum is 100. Pass `nextPageToken` as `pageToken` with the same
filters until the token is empty.

## Migration

None required. The payout status and reason fields are unchanged. Use the
`PAYOUT_FAILED` filter to find these runs.
