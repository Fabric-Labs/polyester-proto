---
services:
  - notifications.v1.NotificationService
kind: added
breaking: false
wire_compatible: true
---

## What and why

A trading bot's code can send its owner a message with `bot.notify(text)`.
Each message now reaches the owner's notification center as a notification of
the new type `BOT_MESSAGE` (19), in category `BOTS`.

- `NotificationType.BOT_MESSAGE = 19`: a message a bot's own code sent its
  owner. Its detail is `bot`.
- `BotNotice.message = 10`: the bot's words, BOT_MESSAGE only. It is
  untrusted text: one line of at most 200 bytes of UTF-8, never empty, ending
  with "…" when shortened. Control and format characters are removed, line
  breaks read as spaces, and markup characters and links read as look-alikes.
- `BotNotice.held_back_messages = 11`: BOT_MESSAGE only. How many earlier
  messages of the bot were not sent since the last one that was, because a bot
  sends at most one a call and ten in any hour. 0 when none were held back.

The notification's `title` ("Message from your bot") and `text` are fixed
words naming the bot and the messages held back. They never hold the bot's
message, which only `bot.message` carries.

## How clients use it

Read a bot's messages with the existing calls, for example only the `BOTS`
category:

```http
POST /notifications.v1.NotificationService/ListNotifications
{"categories": ["BOTS"], "limit": 25}
```

A `BOT_MESSAGE` notification carries `bot.botId`, `bot.botName`,
`bot.subaccountId`, `bot.message` and, when messages were held back,
`bot.heldBackMessages`. `GetNotificationCounts` counts the new type under
`BOTS`.

## Migration

None: both fields and the enum value are new. A client that doesn't know
`BOT_MESSAGE` shows the notification by its title and text, which name the bot
but not its message.
