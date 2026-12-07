---
services:
  - notifications.v1.NotificationService
kind: added
breaking: false
wire_compatible: true
---

## What and why

When a user approves stopping a trading bot in Telegram, their security notification carries `telegramApproval.action` equal to `STOP_BOT` (12). Its summary and parameters identify the bot and whether the user chose to keep or cancel its open orders.

## How clients use it

Read security notifications, newest first, with the existing notification request.

```http
POST /notifications.v1.NotificationService/ListNotifications
Content-Type: application/json

{"categories":["SECURITY"],"limit":10}
```

Display “Stop trading bot” with the recorded summary and parameters. This notification records approval. Read the bot’s status to see whether the stop has completed.

## Migration

Clients that display a label for each action should add one for `STOP_BOT`.
