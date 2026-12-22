---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`TelegramApprovalNotSentReason` gains `TRIGGER_CHANGED_BEFORE_SEND = 3`: the
trigger an account holder approved a change of changed before the change was
sent, so it was no longer what was approved. Nothing was sent and nothing
changed.

Such an approval's outcome is now `NOT_SENT` with this reason and no items.
It was `REFUSED` with an item whose `reject_reason` was `TRIGGER_CHANGED`,
although the exchange never saw the request. `REFUSED` now always means that
the exchange refused the action.

It applies to the actions `MODIFY_TRIGGER`, `PAUSE_TRIGGER` and
`RESUME_TRIGGER`. Outcomes already recorded keep what they say.

## How clients use it

Read `telegramApproval.outcome` on a notification of type
`TELEGRAM_APPROVAL`, from `ListNotifications` (newest first, default 25, max
100 per page) or `GetNotification`:

```bash
curl -sS https://<api-host>/notifications.v1.NotificationService/ListNotifications \
  -H 'Authorization: Bearer <session token>' \
  -H 'Content-Type: application/json' -d '{"limit": 25}'
```

```json
{
  "telegramApproval": {
    "action": "MODIFY_TRIGGER",
    "outcome": {
      "result": "NOT_SENT",
      "notSentReason": "TRIGGER_CHANGED_BEFORE_SEND"
    }
  }
}
```

Tell the account holder that nothing was sent because the trigger changed
after they approved, and that they can ask for the change again. It needs a
new approval.

## Migration

None required: `result` already says that nothing was sent. A client that
shows a text per `not_sent_reason` adds one for the new value, and keeps a
general "not sent" text for a value it does not know.
