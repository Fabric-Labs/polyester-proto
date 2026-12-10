---
services:
  - notifications.v1.NotificationService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`AdminKeyActionNotice` gains two counts, `ip_allowlist_added_not_shown` and
`ip_allowlist_removed_not_shown`. They count the IP allowlist entries that
`api_key_changes.ip_allowlist` leaves out.

An admin API key change lists at most 64 entries added and 64 removed, the
existing limit of `auth.v1.ActivityListChange`. A key whose allowlist was set
before the 32-entry limit can hold more entries, and replacing that allowlist
removes them all. The notice then lists the first 64 entries removed and
counts the rest, so it stays complete in what it says without growing past
its size.

Every text the notice copies now has a declared maximum:

- the five names (`admin_key_label`, `key_label`, `subaccount_label`,
  `policy_name`, `previous_policy_name`): at most 64 characters each;
- the text values in `api_key_changes` and `policy_changes`: icons and colors
  at most 32 characters, descriptions at most 256, every other text at most 64.

These match the limits on those values today. A value stored before a limit
existed can be longer. The notice then shows its first characters followed by
"…", and the result still counts within the maximum. So no stored value can
make a notice too large.

`previous_policy_name` is now documented more precisely. It is the name of
the replaced policy as it was when the notification was recorded. It is empty
when the same policy was bound again, because the change then has no
`from_id`.

The counts are new fields, and the maxima and the previous-policy wording
change comments only. No field, number or value changed.

## How clients use it

No new RPC. The counts arrive in the existing `ListNotifications` and
`GetNotification` responses, in `Notification.detail.adminKeyAction`:

```bash
curl -sS https://<api-host>/notifications.v1.NotificationService/GetNotification \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"notificationId": "1234567890"}'
```

```json
{
  "adminKeyAction": {
    "action": "UPDATE_API_KEY",
    "apiKeyChanges": {
      "ipAllowlist": { "added": ["203.0.113.10/32"], "removed": ["198.51.100.0/24", "..."] }
    },
    "ipAllowlistRemovedNotShown": 336
  }
}
```

- A count is 0 (omitted in JSON) when its list shows every entry.
- The listed entries are the first ones, in the order the allowlist held them.
- `auth.v1.ApiKeyService.GetApiKey` returns only the key's current allowlist.
  It can show the added entries left out while they are still listed, but
  never the removed ones: no call returns them once they are gone.
- A name or text value that ends with "…" may have been cut to its maximum.
  Show it as it is.

## Migration

None. Both fields are new and default to 0; a client that ignores them still
reads every notification. Values within their maximum are unchanged.
