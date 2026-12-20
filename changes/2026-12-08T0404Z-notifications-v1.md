---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Auto-withdraw notices now arrive in the `AUTO_WITHDRAW` category. Each
payout that completes on chain or fails, and each pause that stops a rule,
produces one notice per recipient; a payout to an internal account, which
auto-withdraw does not make, has none. Three changes let every such outcome be
reported:

- `AutoWithdrawFundsLocation.FUNDS_LOCATION_UNCONFIRMED` (4): the payout's
  withdrawal was accepted, but how it ended, and so where its funds are,
  could not be confirmed. The notification asks the user to check the
  account's Funding and Trading balances. No later notice updates it.
- `AutoWithdrawNotice.tx_hash` may be empty on `AUTO_WITHDRAW_PAYOUT_SENT`
  when the payout's withdrawal flow reported no destination transaction.
- `AutoWithdrawNotice.tx_hash` is also empty when it is longer than 256
  bytes; the run's steps show it.

## How clients use it

Nothing new to call. List the notices as before:

```http
POST /notifications.v1.NotificationService/ListNotifications
{"categories": ["AUTO_WITHDRAW"]}
```

Treat `FUNDS_LOCATION_UNCONFIRMED` as not confirmed and show the
notification's text. Show a sent payout's transaction only when `tx_hash` is
set.

## Migration

None. The enum value is additive, and a client that does not know it shows
the notification's title and text, which state the situation. A client that
assumed `tx_hash` is always set on a sent payout should check for empty.
