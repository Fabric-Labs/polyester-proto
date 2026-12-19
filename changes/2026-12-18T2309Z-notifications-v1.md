---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`BotNotice.sent_at` (`google.protobuf.Timestamp`) is new. It is set on
`BOT_MESSAGE` notifications only: when the bot sent the message, the time of
the event whose handler call sent it.

A bot sends at most ten messages in any rolling hour, and that hour is
counted by `sent_at`. A notification's `created_at` is when it was
delivered, which follows the send by a varying delay. So eleven
`BOT_MESSAGE` notifications of one bot can show `created_at` times within an
hour while no hour of their `sent_at` times holds more than ten. Clients that
show or check when a bot sent a message should use `sent_at`.

## How clients use it

Read a bot's messages as before; each `BOT_MESSAGE` now carries
`bot.sentAt`:

```bash
curl -sS https://<api-host>/notifications.v1.NotificationService/ListNotifications \
  -H 'Content-Type: application/json' -d '{"categories": ["BOTS"], "limit": 100}'
```

```json
{
  "notificationId": "3894968062940634579",
  "type": "BOT_MESSAGE",
  "category": "BOTS",
  "createdAt": "2026-12-18T05:08:27.987024Z",
  "bot": {
    "botId": "8254324380877312289",
    "botName": "My bot",
    "subaccountId": "6118369364224503345",
    "message": "Refill received",
    "heldBackMessages": 2,
    "sentAt": "2026-12-18T05:08:10.500000Z"
  }
}
```

`GetNotification` returns the same field. `sent_at` is unset for every other
notification type.

## Migration

None: the field is additive. Clients that count a bot's messages per hour
should count by `sent_at` instead of `created_at`. `BOT_MESSAGE`
notifications recorded before this change carry no `sent_at`.
