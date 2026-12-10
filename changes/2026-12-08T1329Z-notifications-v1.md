---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`TelegramApprovalOutcome.items` now states the item rules for each result.
They were partly stated before, and only for `REFUSED`:

- An item with a `reject_reason` was refused. An order the exchange
  acknowledged and then rejected, for example a post-only order that would
  have traded at once, keeps its `order_id`.
- `ACCEPTED` has no refused item.
- `PARTLY_ACCEPTED` has refused items and others.
- `REFUSED` has only refused items. Earlier wording required only one item
  with a reason.
- `UNCONFIRMED` has at least one item that was not refused, whose outcome is
  not confirmed. It may also have refused items.
- `NOT_SENT` has no items.
- An action that sends no order has one item, for its one request.

`TelegramApprovalOutcomeItem.reject_reason` is now documented as empty when
the exchange did not refuse the item, rather than when it accepted it: an
item of an unconfirmed outcome has no reason either.

No outcome is published yet, so no client has seen one that breaks these
rules.

## How clients use it

Read the result first, then the items. Use `reject_reason` to tell refused
items from the others, never `order_id`:

```json
{
  "result": "PARTLY_ACCEPTED",
  "items": [
    { "clientOrderId": "o1", "orderId": "73841732487169" },
    { "clientOrderId": "o2", "rejectReason": "insufficient balance" }
  ]
}
```

## Migration

None. The fields and their encoding are unchanged; the comments now state
what every outcome guarantees.
