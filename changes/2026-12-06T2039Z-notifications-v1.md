---
services:
  - notifications.v1.NotificationService
kind: added
breaking: false
wire_compatible: true
---

## What and why

The assistant can now resume a paused trading bot, return a stopped bot's available balances to the main account, and claim today's daily reward. Each happens only after the user approves it on a card, as with the assistant's other account changes. An approval given from Telegram is reported in the notification center as a security notice, so `TelegramApprovalAction`, the action such a notice names, gains three values:

- `RESUME_BOT`: resume a paused trading bot, which trades again with its configuration and allocated funds.
- `RETURN_BOT_FUNDS`: return a stopped trading bot's available balances to the main account.
- `CLAIM_DAILY_REWARD`: claim today's daily reward, paid to the main account or a sub-account it owns.

No message, field or RPC changes.

## How clients use it

`ListNotifications` and `GetNotification` return a Telegram approval notice as before, in `Notification.telegram_approval`, and its `action` can now be one of the new values:

```json
{"telegramApproval":{"approvalId":"7001","action":"RESUME_BOT","accountId":"9001","summary":"Resume bot Weekly Grid. The bot trades again with its configuration and allocated funds.","parameters":[{"label":"Version","value":"v2"}],"approvedAt":"2026-12-06T20:00:00Z"}}
```

Post `{}` to `/notifications.v1.NotificationService/ListNotifications`, or call the REST view as before. Show the notice's `summary` and `parameters` as they are; the action only labels the notice.

## Migration

None: the values are new. A client built before them reads an unknown action as its number in binary, or as an unrecognized name in JSON. It should label such a notice with a generic "Approved from Telegram" title and still show its summary.
