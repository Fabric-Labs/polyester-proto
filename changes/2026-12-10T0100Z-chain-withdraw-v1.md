---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
  - auth.v1.SubaccountViewService
  - notifications.v1.NotificationService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

Auto-withdraw rules now have their own identity, so an account can manage a
rule by its ID and later hold several rules. Every breaking change of this
redesign is in this release, so clients update once.

### chain.withdraw.v1

- Each rule has a public `rule_id` (prefix `awrl_`) that stays the same across
  all its versions and is never reused, also after the rule is deleted.
- `GetAutoWithdrawRule(subaccount_id)` is replaced by
  `ListAutoWithdrawRules(subaccount_id)`, which returns the account's rules,
  and `GetAutoWithdrawRule(rule_id)`, which returns one rule. An account holds
  at most one rule for now; a second create answers
  `AUTO_WITHDRAW_RULE_LIMIT_REACHED` with `ErrorDetail.max_rules`.
- `SetAutoWithdrawRule` without `rule_id` creates a rule; with `rule_id` and
  `expected_version` it replaces the rule's latest version. A create retried
  with the same step-up proof returns the rule it created.
- `SetAutoWithdrawRuleEnabled` takes `rule_id`. New `DeleteAutoWithdrawRule`
  deletes a rule: it stops paying at once, needs no step-up, and its ID keeps
  naming its runs and account activity.
- A rule sets its payout mode: `sweep { destinations[], min_usd_value_e18 }`.
  Each destination is `{ target { asset_id, destination_chain_id,
  destination_address }, min_amount_e18, max_amount_e18, keep_at_least_e18,
  min_floor_e18 }`. Every existing rule is a sweep rule.
- `keep_at_least_e18`: auto-withdraw sends only what is above this amount when
  it calculates the payout. The account's other activity between the
  calculation and the payout, such as trades, withdrawals and fees, can leave
  less on the account.
- `payout_asset_id` and `conversion_twap_duration_ms` move into `conversion {
  payout_asset_id, source_asset_ids, twap_duration_ms }`. A conversion now
  lists the assets it converts; any other asset is never converted and stays
  on the account.
- `PreviewAutoWithdrawRun` becomes `PreviewAutoWithdrawRuns`: one preview per
  rule, each with its `rule_id`, and `computed_at` once for all. Status
  `NO_RULE` is removed: an account without a rule has an empty list.
- `ListAutoWithdrawRuns` takes an optional `rule_id` filter, and each run
  carries its `run_id` and `rule_id`.
- Name: a rule may carry a `name` of at most 64 printable characters.
- New error codes: `AUTO_WITHDRAW_RULE_ID_INVALID`,
  `AUTO_WITHDRAW_RULE_NOT_FOUND`, `AUTO_WITHDRAW_RULE_DELETED`,
  `AUTO_WITHDRAW_RULE_LIMIT_REACHED`, `AUTO_WITHDRAW_RULE_NAME_INVALID`,
  `DUPLICATE_DESTINATION_ASSET`, `PAYOUT_MODE_REQUIRED`,
  `SWEEP_MAX_BELOW_MIN`, `CONVERSION_SOURCES_REQUIRED`,
  `CONVERSION_SOURCE_INVALID`. Sweep amounts that are not a whole number of
  the destination token's units answer `AMOUNT_EXCEEDS_ROUTE_PRECISION`.
- A refused field's `ErrorDetail.field_path` follows the new shape, such as
  `sweep.destinations[0].target.destination_address`.
- New pause reason `reauthorization_required`: a rule authorized before this
  release pauses once and is resumed with a fresh step-up. A rule with a
  conversion must instead be set again with its source assets.

### auth.v1 (additive)

`ActivityDetails.auto_withdraw_rule` gains `rule_id` and `name`, and a deleted
rule appears with action `DELETED`. The event's item and identity do not
change.

### swap.quickswap.v1

- `ListVaultPayoutRules` returns `vaults[]`: each vault with its `rules[]`
  (each with `rule_id`, `name`, `sweep`, `conversion`) and the
  `assets_without_destination` no rule pays.
- `ListUpcomingPayouts` returns `vaults[]`: each vault with one
  `upcoming_payouts[]` entry per rule, each with its `rule_id`.
- `Payout` carries `rule_id`; a payout rule destination carries
  `keep_at_least`.

### notifications.v1

Documentation only: read an auto-withdraw notice's rule with
`GetAutoWithdrawRule(rule_id)`.

## How clients use it

List the account's rules, then read or change one by its ID:

```http
POST /chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawRules
{"subaccountId": "0"}

POST /chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRule
{
  "expectedVersion": 0,
  "name": "Weekly sweep",
  "schedule": {"cadence": "WEEKLY", "weekday": "MONDAY", "minuteOfDay": 540},
  "sweep": {
    "destinations": [{
      "target": {"assetId": 2, "destinationChainId": "8453", "destinationAddress": "0x..."},
      "minAmountE18": {"lo": "1000000000000000000"},
      "maxAmountE18": {"hi": "5", "lo": "7766279631452241920"},
      "keepAtLeastE18": {"hi": "2", "lo": "13106511852580896768"}
    }]
  }
}
```

REST:

- `GET /v1/auto-withdraw/rules?subaccountId=` lists the rules.
- `GET /v1/auto-withdraw/rules/{rule_id}` reads one rule.
- `PUT /v1/auto-withdraw/rules` creates a rule, or replaces one when the body
  names `ruleId`.
- `PUT /v1/auto-withdraw/rules/{rule_id}/enabled` pauses or resumes a rule.
- `DELETE /v1/auto-withdraw/rules/{rule_id}?expectedVersion=` deletes a rule.
- `GET /v1/auto-withdraw/runs?ruleId=` lists runs, optionally of one rule; the
  page token is bound to the `ruleId` filter.
- `GET /v1/auto-withdraw/previews` previews every rule.

Creating, changing and resuming a rule need a fresh step-up; pausing and
deleting do not. API keys with `READ_AUTO_WITHDRAW` read rules, runs and
previews.

## Migration

1. Replace `GetAutoWithdrawRule(subaccount_id)` with
   `ListAutoWithdrawRules(subaccount_id)`, and keep each rule's `rule_id`.
2. To change a rule, send `SetAutoWithdrawRule` with its `rule_id` and
   `expected_version`. To create one, omit `rule_id` and send
   `expected_version` 0.
3. Send `SetAutoWithdrawRuleEnabled` with `rule_id`.
4. Move destinations under `sweep.destinations`, each with its address fields
   under `target`, and `min_usd_value_e18` under `sweep`.
5. Move `payout_asset_id` and `conversion_twap_duration_ms` into `conversion`,
   and list `source_asset_ids`.
6. Call `PreviewAutoWithdrawRuns` and read `previews[]`; treat an empty list as
   "no rule".
7. Broker clients: read `vaults[].rules[]` from `ListVaultPayoutRules` and
   `vaults[].upcoming_payouts[]` from `ListUpcomingPayouts`.
8. Expect each existing enabled rule to pause once with
   `reauthorization_required`. Resume it with a step-up. Set a converting rule
   again with its source assets.
9. REST paths change from `/v1/auto-withdraw/rule`,
   `/v1/auto-withdraw/rule/enabled` and `/v1/auto-withdraw/preview` to the
   paths above.
