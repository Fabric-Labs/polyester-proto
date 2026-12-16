---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`ListBrokerActivity` now protects member privacy by masking actor IP addresses
for Finance. Owners and Admins still see full addresses when available.
The `ip` field remains a string and user agents are unchanged.

## How clients use it

Use an Owner, Admin or Finance session to list activity.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListBrokerActivity
Content-Type: application/json

{"broker":"acme","limit":50}
```

The equivalent REST request is `GET /v1/quickswap/brokers/acme/activity?limit=50`.
Events are newest first. The default page size is 50 and the maximum is 200.
Pass `nextPageToken` as `pageToken` with the same filters until the token is empty.

## Migration

None. The `ip` field uses the same masked format as account activity,
such as `198.***.***.7`. It can be absent on system events.
