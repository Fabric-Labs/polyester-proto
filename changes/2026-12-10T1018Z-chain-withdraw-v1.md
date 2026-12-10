---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Correction to 2026-12-10T0100Z-chain-withdraw-v1: v0.94.5 does not pause existing rules; they carry over unchanged, and only a converting rule without explicit sources must be set again.

This release deletes every existing auto-withdraw rule with its runs: rules
are set again with this contract. No field, message or RPC changes; the
reason values change as follows.

- `AutoWithdrawPause.reason` and the `reason` of an
  `AUTO_WITHDRAW_RULE_PAUSED` notification no longer list
  `reauthorization_required`, which is removed: no rule pauses to be
  authorized again. The pause reasons are `destination_not_whitelisted`, `destination_invalid`
  and `authority_revoked`.
- `AutoWithdrawStep.reason` lists `mandate_format_outdated`: the rule was
  authorized in an earlier rule format and nothing was paid. No rule set
  with this contract produces it.

## How clients use it

Read the reasons as before: they are machine-readable strings. Show an
unknown value as a generic failure or pause. A paused rule carries its
reason:

```
POST /chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawRules
{}
```

`rules[].pause.reason` is `destination_not_whitelisted`,
`destination_invalid` or `authority_revoked`.

## Migration

1. Expect no existing rule or run after the upgrade: set each rule again.
2. No field changes. A client that handles `reauthorization_required` may
   keep doing so; it is no longer sent.
