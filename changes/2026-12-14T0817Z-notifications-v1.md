---
services:
  - notifications.v1.NotificationService
kind: added
breaking: false
wire_compatible: true
---

## What and why

Two new bot notifications in the `BOTS` category tell the owner when a bot's
code keeps failing and when it runs normally again. Before this change, a bot
whose code raised an error on every candle kept running with no notice at
all.

- `NotificationType.BOT_CALLS_FAILING` (17): calls of a bot's code keep
  failing. A bot gets at most one a day, once 3 calls failed since the first
  of them.
- `NotificationType.BOT_CALLS_RECOVERED` (18): a bot that was told its code
  kept failing runs without error again. It is sent only after a
  `BOT_CALLS_FAILING` for that bot.
- `BotNotice.call_failures` (`BotNoticeCallFailures`, field 9) is set for both
  types:
  - `failed_calls` (`uint32`, at least 1);
  - `since` (`Timestamp`): when the first failed;
  - `first_handler` (`string`, for example `on_candle`);
  - `recovered_at` (`Timestamp`, `BOT_CALLS_RECOVERED` only);
  - `latest_error` (`string`, `BOT_CALLS_FAILING` only): the latest error the
    bot's code produced, as the text shows it: one plain line of at most 200
    characters, with markup and link syntax shown as look-alikes.

## How clients use it

Filter or count them like the other bot notifications, with the category `BOTS`.
Each arrives with its `title` and `text` already written, so a client that
doesn't know the new types still shows them.

```text
POST /notifications.v1.NotificationService/ListNotifications
{"categories": ["BOTS"]}

{"notifications": [{"type": "BOT_CALLS_FAILING",
  "text": "Your bot DCA BTC keeps failing: 3 calls failed since 2026-12-14 09:01:00 UTC. Latest error: KeyError: 'close'",
  "bot": {"botId": "1234567890123456789", "botName": "DCA BTC",
    "callFailures": {"failedCalls": 3, "since": "2026-12-14T09:01:00Z",
      "firstHandler": "on_candle", "latestError": "KeyError: 'close'"}}}]}
```

`latest_error` is text the bot's own code produced. Show it only as plain
text, never as markup or a link.

## Migration

None: the types and the field are new. A client that doesn't know them shows
the notification by its title and text, as before.
