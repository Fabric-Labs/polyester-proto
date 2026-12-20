---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Four notification types can now be shown as one complete sentence from the
notification alone, with names instead of only IDs, and with what happened
after the event. Every change is a new field, message or enum; no field,
number or value changed.

- `NoticeField.amount` (`AssetAmount`): a notice parameter that is one amount
  of one asset also carries it as an exact decimal string and an asset code.
- `TelegramApprovalNotice`: `account_label`, `symbol_id`, `symbol`, and
  `outcome` (`TelegramApprovalOutcome`): what happened to the approved action
  (`TelegramApprovalResult`: `ACCEPTED`, `PARTLY_ACCEPTED`, `REFUSED`,
  `NOT_SENT`, `UNCONFIRMED`), why it was not sent
  (`TelegramApprovalNotSentReason`: `EXPIRED_BEFORE_SEND`,
  `SEND_NOT_STARTED`), one item per order with its client order ID, order ID
  and reject reason, and when the outcome was recorded.
- `BrokerAllowlistNotice`: `vault_label`, `requested_by_username`, and
  `current_state` (`BrokerAllowlistChangeState`): the change's status, failure,
  close time and, for an applied added address, `payable_from`. Status and
  failure reuse `swap.quickswap.v1.AllowlistChangeStatus` and
  `swap.quickswap.v1.AllowlistChangeFailure`.
- `AdminKeyActionNotice`: `admin_key_label`, `key_label`, `subaccount_label`,
  `policy_name`, `previous_policy_name`, and the oneof `changes`: the values
  before and after, as the account's activity shows them
  (`auth.v1.ActivityApiKeyDetails` or `auth.v1.ActivityPolicyDetails`).
- `TelegramLinkNotice`: `telegram_user_id`, `telegram_username`,
  `telegram_display_name`, and the `source_ip` and `user_agent` of the
  signed-in session that confirmed the link.

Names are recorded as they were when the event happened. `outcome` and
`current_state` are not frozen: they report the latest state each time the
notification is read.

## How clients use it

No new RPC. The fields arrive in the existing `ListNotifications` and
`GetNotification` responses, inside `Notification.detail`:

```bash
curl -sS https://<api-host>/notifications.v1.NotificationService/GetNotification \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"notificationId": "1234567890"}'
```

- `TelegramApprovalNotice.outcome` is not set until the approved action ends.
  `not_sent_reason` is set only for `NOT_SENT`, and `items` is empty for it.
- `BrokerAllowlistNotice.current_state` is not set when the caller may no
  longer read the broker, for example a member who has left it; show the
  notification's own event and text then. `payable_from` is set only for an
  applied added address whose listing time is known and that is still on the
  allowlist.
- A notification cached by its ID must be read again for the latest `outcome`
  or `current_state`.
- Until the server fills them, every new field is empty or not set.

## Migration

None: every change is additive, and a client that ignores the new fields
behaves as before.
