---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The notification center now reports auto-withdraw activity, so an account
hears about its payouts and paused rules without opening the payout history:

- Four new `NotificationType` values, all in the new category
  `NotificationCategory.AUTO_WITHDRAW`: `AUTO_WITHDRAW_PAYOUT_SENT` (a payout
  completed on chain), `AUTO_WITHDRAW_PAYOUT_FAILED` (a payout failed, with
  where its funds are), `AUTO_WITHDRAW_RULE_PAUSED` (a rule paused itself,
  with why) and `AUTO_WITHDRAW_PAYOUT_SKIPPED_INSUFFICIENT_BALANCE` (a
  fixed-amount payout was skipped because the balance could not cover it).
- A new detail, `Notification.auto_withdraw` (`AutoWithdrawNotice`): the main
  account and sub-account the rule belongs to, the broker name for a
  QuickSwap broker vault, the rule (`rule_id`, a new `awrl_` public ID, and
  `rule_version`), the run (`run_id`, `awr_`), the asset and
  `amount_e18`, the destination, the transaction hash, the reason and when
  it happened. For a sent payout, `amount_e18` is the gross amount withdrawn,
  network fee included: the destination receives it less the network fee.
  For a failed payout, it is the gross amount of the attempted payout,
  network fee included, and `funds_location` says where those funds are. For
  a skipped fixed payout, it is the amount the destination was to receive,
  with the network fee on top. A pause's `reason` is
  `destination_not_whitelisted`, `destination_invalid`, `authority_revoked`
  or `reauthorization_required` (the rule's signed authorization expired:
  sign it again with a fresh step-up).
- A new enum, `AutoWithdrawFundsLocation`, set on a failed payout: the funds
  stay on the account, were refunded as zTokens to the account's smart
  account wallet less the network fee, or are settled by Zipper outside
  Polyester Chain.
- A new public ID kind in `polyester.api.IdKind`: `ID_KIND_AUTO_WITHDRAW_RULE`
  (prefix `awrl`).

The account's main account receives each notice. For a QuickSwap broker
vault, every Owner and Finance member of the broker receives it. Every notice
is also sent to the recipient's Telegram account when one is linked.

## How clients use it

List them with the existing call, filtered by the new category:

```http
POST /notifications.v1.NotificationService/ListNotifications
{"categories": ["AUTO_WITHDRAW"]}
```

Each notification's `type` says which event it is and `auto_withdraw` holds
its facts. To open the rule or the run, use the typed fields, not a URL: read
the rule with `chain.withdraw.v1.AutoWithdrawService.GetAutoWithdrawRule` for
the account it belongs to (`subaccount_id`, or the main account) and its runs
with `ListAutoWithdrawRuns`. For a broker vault (`broker` set), read the run
with `swap.quickswap.v1.QuickSwapBrokerService.GetPayout` (`broker`,
`run_id`) and the rule with `ListVaultPayoutRules`. Reading a rule or a run
by `rule_id` or `run_id` for every account comes with a later change, which
documents those reads.
`amount_e18` is in 18-decimal asset units; `asset_id` is the ledger asset.
`GetNotificationCounts` returns the four new types, in enum order, after
`ADMIN_KEY_ACTION`.

## Migration

None. The values and the detail are additive. A client built before them
shows a notification of an unknown type with its title and text only, as the
`detail` comment already requires.
