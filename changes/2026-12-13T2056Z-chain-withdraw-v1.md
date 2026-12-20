---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - notifications.v1.NotificationService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

Auto-withdraw history now says what it could only point at before, and a
rule's creation time no longer moves.

- `AutoWithdrawRule.created_at` (field 11) is now the rule's original
  creation time, the same on every version. Before, it reset on every change,
  pause and resume, which was a defect: the original time could not be read
  anywhere.
- `AutoWithdrawRule.updated_at` (`google.protobuf.Timestamp`, field 13) is the
  current version's time: the rule's latest change, pause or resume. It equals
  `created_at` on version 1.
- `AutoWithdrawRun.rule_name` (`string`, field 12) and
  `AutoWithdrawNotice.rule_name` (`string`, field 15): the rule's label on the
  version the run executed or the notification refers to (`rule_version`).
  Renaming or deleting the rule later never changes it. Empty when that
  version had no label.
- `AutoWithdrawStep.funds_location` (field 13): where the funds of a failed
  step are. Unset unless the step's state is `STEP_FAILED`. A failed step
  always reports the same location as its `AUTO_WITHDRAW_PAYOUT_FAILED`
  notification.
- The enum `AutoWithdrawFundsLocation` moved from `notifications.v1` to
  `polyester.type.v1` (file `polyester/type/v1/auto_withdraw_funds_location.proto`),
  so the step and the notification share one type. Its value names and
  numbers are unchanged. `AutoWithdrawNotice.funds_location` (field 12) and
  the new `AutoWithdrawStep.funds_location` both use it.
- `AutoWithdrawConversion.payout_asset_id` (`uint32`, field 14): the asset the
  conversion converts into, which `received_amount_e18` is in. It is the
  payout asset of the rule version the run executed, and it is set on every
  conversion, including one that was not converted.

## How clients use it

Read the fields where a rule, a run or an auto-withdraw notification is
shown. No request changes.

```text
POST /chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawRuns
{"subaccountId": "1234567890123456789"}

{"runs": [{
  "ruleId": "2345678901234567890", "ruleVersion": 1, "ruleName": "Payroll",
  "state": "RUN_FAILED",
  "steps": [{"assetId": 7, "state": "STEP_FAILED", "reason": "withdrawal_failed",
             "fundsLocation": "FUNDS_REFUNDED_TO_SMART_ACCOUNT_WALLET"}],
  "conversions": [{"sourceAssetId": 21, "payoutAssetId": 7, "isTerminal": true,
                   "skipReason": "policy_denied"}]}]}

POST /chain.withdraw.v1.AutoWithdrawService/GetAutoWithdrawRule
{"ruleId": "2345678901234567890"}

{"rule": {"version": 4, "createdAt": "2026-12-01T09:00:00Z",
          "updatedAt": "2026-12-13T20:41:13.023179Z"}}
```

REST carries the same fields: `updatedAt` on a rule
(`GET /v1/auto-withdraw/rules`, `GET /v1/auto-withdraw/rules/{rule_id}` and
the rule the write methods return), and `ruleName`, `steps[].fundsLocation`
and `conversions[].payoutAssetId` on a run (`GET /v1/auto-withdraw/runs` and
`GET /v1/auto-withdraw/runs/{run_id}`). `fundsLocation` keeps the enum's
names, such as `FUNDS_ON_ACCOUNT`, and is absent on a step that did not fail.

`funds_location` values: `FUNDS_ON_ACCOUNT` (the payout failed before it left
the account), `FUNDS_REFUNDED_TO_SMART_ACCOUNT_WALLET` (the amount less the
network fee was refunded as zTokens to the account's smart account wallet),
`FUNDS_SETTLED_OUTSIDE_POLYESTER_CHAIN` (the withdrawal failed after its
destination transaction was sent) and `FUNDS_LOCATION_UNCONFIRMED` (the
withdrawal was accepted and how it ended could not be confirmed).

Runs and notifications recorded before this change read the same way: the
values come from what each run already stored. A notification created before
the change has an empty `rule_name`.

## Migration

1. Import `AutoWithdrawFundsLocation` from `polyester.type.v1`
   (`polyester/type/v1/auto_withdraw_funds_location`) instead of
   `notifications.v1`. The value names and numbers are the same, so binary
   and JSON messages are unchanged and no stored value needs converting.
2. `createdAt` on a rule is now its original creation time. A client that
   showed it as the time of the rule's latest change reads `updatedAt`
   instead. A client that showed it as when the rule was created needs no
   change, and now shows the right time for a rule that was edited, paused or
   resumed.

Nothing else changes: the other fields are new.
