---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

An account can now hold up to 8 rules, so List, Preview and the broker's per-vault view can return several rules.

## How clients use it

### chain.withdraw.v1

List the rules on the authenticated root account with this ConnectRPC request, or use `GET /v1/auto-withdraw/rules`.

```http
POST /chain.withdraw.v1.AutoWithdrawService/ListAutoWithdrawRules
Content-Type: application/json

{}
```

Use the subaccount selector to list another authorized account's rules. Match each entry from `PreviewAutoWithdrawRuns` (`GET /v1/auto-withdraw/previews`) to its rule ID. Account run history spans all rules by default. Pass a rule ID to narrow the history and follow the returned page token.

Rules can cover the same asset. Runs on an account execute one at a time. Paused rules count toward the limit. Deleting a rule frees a place for a new one. Creating a ninth live rule returns `AUTO_WITHDRAW_RULE_LIMIT_REACHED` with `max_rules` equal to 8.

### swap.quickswap.v1

For broker vaults, iterate all rules returned by `ListVaultPayoutRules` and all previews returned by `ListUpcomingPayouts`. Several entries can belong to one vault.

## Migration

Clients already iterating the lists need no changes. Clients selecting the first entry should select by rule ID and use the selected rule's ID and version for updates or deletion.
