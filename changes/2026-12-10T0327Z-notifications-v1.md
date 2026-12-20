---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`TelegramApprovalOutcomeItem.reject_reason` names one more reason, besides
the exchange's own refusal code and `NOT_SENT_UNLISTED_TRIGGER`:
`NOT_SENT_ALREADY_ENDED`. A cancel of every open order checks each order
right before its batch is sent. An order that has already ended by then (it
filled, or it was cancelled another way) has nothing to cancel, so its cancel
is not sent. Its item is then refused with this reason, so it never reads as
a cancel the exchange accepted.

`NOT_SENT_UNLISTED_TRIGGER` now also covers a trigger whose cancel was not
sent, because its batch was stopped before it.

Only the comments changed: no field or encoding.

## How clients use it

An item with a `reject_reason` was refused, whichever reason it carries.
Show `NOT_SENT_ALREADY_ENDED` as "not cancelled: it had already ended, so
there was nothing to cancel". Read the order to see how it ended.

The outcome comes with the notifications, as before:

```http
POST /notifications.v1.NotificationService/ListNotifications
Content-Type: application/json

{"limit": 20}
```

An item of an approval outcome in that answer, for an order that had
already ended:

```json
{"orderId": "9007199254740993", "rejectReason": "NOT_SENT_ALREADY_ENDED"}
```

## Migration

None: one more value of an existing string field, which clients already show
as a refusal.
