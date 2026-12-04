---
services:
  - notifications.v1.NotificationService
kind: added
breaking: false
wire_compatible: true
---

## What and why

A Telegram approval notification can identify the cancellation of an account holder's Swap. Its `telegramApproval.action` is `CANCEL_SWAP` (11). The summary and parameters identify the approved Swap.

## How clients use it

Read the caller's notifications, newest first. For example, the following ConnectRPC request returns up to ten security notifications.

```http
POST /notifications.v1.NotificationService/ListNotifications
Content-Type: application/json

{"categories":["SECURITY"],"limit":10}
```

Show “Cancel Swap” for this action and display its summary and parameters. The notification records approval. Read the Swap to find its execution status.

## Migration

Clients with an exhaustive action display should add a label for `CANCEL_SWAP`.
