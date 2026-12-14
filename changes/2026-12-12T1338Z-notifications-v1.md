---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The notification center groups margin restrictions, liquidation starts and
ends, and lending-pool losses under the new `LENDING` category. The four
types are `MARGIN_RESTRICTED`, `LIQUIDATION_STARTED`,
`LIQUIDATION_ENDED`, and `LENDING_POOL_COVERING`. Each has typed details
and a plain-text summary. Notices can arrive late. Read the lending account
or pool for its current state.

## How clients use it

Filter the existing notification list:

```http
POST /notifications.v1.NotificationService/ListNotifications
{"categories":["LENDING"]}
```

The list is newest first. Follow `nextPageToken` with the same filters to
read more. The pool loss is the pending amount shown for the pool, in pool
asset units scaled by 10^18. Margin and liquidation notices arrive when
margin trading and their event sources are enabled.

## Migration

None. Existing calls stay the same. Render the title and text when the
notification type or its detail is unfamiliar.
