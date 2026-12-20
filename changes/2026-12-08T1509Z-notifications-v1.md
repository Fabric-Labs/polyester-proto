---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`TelegramApprovalOutcomeItem.reject_reason` names one more reason, besides
the exchange's own refusal code: `NOT_SENT_UNLISTED_TRIGGER`. A cancel of
every open order is sent in batches. When the cancel of an order would end a
trigger the approval did not list, or when that could not be ruled out, the
cancel of that order is not sent. Its item is then refused with this reason,
so it never reads as cancelled. The item does not say where the order stands
now.

`TelegramApprovalOutcomeItem.order_id` now also covers a cancellation: it is
the order the approval cancels, whether or not its cancel was sent.

`reject_reason` is always a code of letters, digits and `_.:-` of at most 128
bytes. When the exchange answered with anything else, it is
`UNREADABLE_REFUSAL_CODE`, and the item stays.

An outcome can name up to 2000 orders and triggers, one per target of a
cancel of every open order. So `ListNotificationsRequest.limit` is now a
maximum: a page may hold fewer notifications when they are large, never
none, and `next_page_token` gives the rest.

Only the comments changed: no field or encoding.

## How clients use it

An item with a `reject_reason` was refused, whichever reason it carries.
Show `NOT_SENT_UNLISTED_TRIGGER` as "not cancelled: the cancel was not sent,
because it would end a trigger you did not approve, or because that could not
be ruled out", and every other reason as the exchange's. Read the order to
see where it stands now.

```json
{
  "result": "PARTLY_ACCEPTED",
  "items": [
    { "orderId": "73841732487169" },
    { "orderId": "73841732487170", "rejectReason": "NOT_SENT_UNLISTED_TRIGGER" }
  ]
}
```

## Migration

None. The fields and their encoding are unchanged, and no outcome is published
yet.
