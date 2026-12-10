---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The notification center now tells the owner about their trading bots. A new
category, `BOTS`, holds three new notification types:

- `BOT_ORDERS_REFUSED`: a bot's orders keep being refused or not sent. Sent at
  most once a day per bot: the first once several orders in a row were refused
  or not sent (or one that no retry can fix was), then a reminder a day later
  while they still are (`continuing`).
- `BOT_ORDERS_RESUMED`: a bot that got `BOT_ORDERS_REFUSED` placed an order the
  exchange accepted again.
- `BOT_PAUSED`: a bot paused. A pause after an environment reset is not
  notified.

Each carries the new detail `Notification.bot` (`BotNotice`): the bot's ID,
name and subaccount, and, by type, its refusals (`refusals`, a
`BotNoticeRefusals`: how many, since when, and the latest's code, exchange
code, market (`latest_symbol_id` and its `latest_symbol`, from the market
catalog) and time), when its orders went through again (`resumed_at`), or
why and when it paused (`pause_reason`, `paused_at`). The detail holds typed
values only, and the notification's text is built from them: neither carries
words a bot or service wrote. Every value is as it was when the notification
was created; read the bot with `strategies.v1.StrategiesService.GetBot` for
where it stands now, the latest refusal's message included.

## How clients use it

List only bot notifications by filtering on the new category:

```http
POST /notifications.v1.NotificationService/ListNotifications
{"categories": ["BOTS"], "limit": 25}
```

`GetNotificationCounts` lists the three new types with their counts, as for
every type. `MarkAllNotificationsRead` takes `BOTS` like any category.

## Migration

None: the types, the category and the detail are new. A client built before
them shows a bot notification's `title` and `text`, as the contract already
says for any type it does not recognize.
