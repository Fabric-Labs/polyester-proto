---
services:
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

Every cadence now checks whether a payout is due before starting a run. Check history explains what happened at each scheduled slot, including amounts held below a minimum, deferrals and missed slots. Identical consecutive hourly holds or misses on one UTC day share a row. A deferred row can later contain its decision and keeps the ID of the run that blocked it.

## How clients use it

Read the root account's checks with `GET /v1/auto-withdraw/checks?limit=20` or send the equivalent ConnectRPC request.

```http
POST /chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawChecks
Content-Type: application/json

{"limit":20}
```

Filter by subaccount, rule, asset, outcomes and UTC time bounds. The inclusive start and exclusive end select individual scheduled slots. Read whole rows newest first by first slot, then newest rule. The default page size is 20 and the maximum is 100. Follow `nextPageToken` with the same caller and filters. Later pages use the first page's window. Amount evidence is an exact integer string scaled by 10¹⁸. Coverage begins with the first observed slot for a rule and retains 90 days by UTC date.

For a `RUN_STARTED` check, pass its public run ID to `GetAutoWithdrawRun` or `GET /v1/auto-withdraw/runs/{run_id}`. An ID without a visible run returns `AUTO_WITHDRAW_RUN_NOT_FOUND`.

## Migration

Clients that use skipped runs to display uneconomic daily, weekly, biweekly or monthly slots should read `ListAutoWithdrawChecks`. A started run can still end skipped. After conversion, its step and run can report `converted_below_minimum`, `balance_no_longer_available` or `conversion_credit_pending`. Handle `LIMIT_OUT_OF_RANGE`, `PAGE_TOKEN_INVALID` and `PAGE_TOKEN_MISMATCH` when listing runs.
