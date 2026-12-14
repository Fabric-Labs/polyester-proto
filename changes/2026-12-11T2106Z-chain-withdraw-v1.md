---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

Auto-withdraw validates the route, amounts, schedule, and conversion sources before saving or resuming a rule. The broker payout rules view now includes fixed payouts, with the amount per destination and the estimated network fee when available. Validation refusals include a stable code and the specific field to correct.

## How clients use it

Pause a rule with `PUT /v1/auto-withdraw/rules/{rule_id}/enabled` and an explicit `enabled` value.

```json
{"expectedVersion": 3, "enabled": false}
```

In ConnectRPC, call `/chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRuleEnabled` with the rule ID, expected version and explicit enabled value. Resume by sending `true` and a fresh step-up proof. When reading broker rules, support both the `sweep` and `fixed` payout alternatives. Use the error code and field path when displaying validation feedback.

## Migration

Always serialize `enabled`, including `false` when pausing. Remove response-only floor and fee fields from rule writes. Use valid source-unit amounts and supported conversion pairs.

Rule names and broker allowlist labels accept join controls and variation selectors in visible text. They reject bidi controls and nonempty text with no visible character.
