---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

Broker Owners, Admins and Finance members can read their broker's recorded activity with a session token. The feed uses the existing activity event type and shows actor IP addresses and user agents when recorded.

## How clients use it

```text
POST /swap.quickswap.v1.QuickSwapBrokerService/ListBrokerActivity
{"broker":"acme","includeBrokerEvents":true,"entityKinds":["ACTIVITY_ENTITY_MEMBER"]}

GET /v1/quickswap/brokers/acme/activity?includeBrokerEvents=true&entityKinds=MEMBER&startTime=2026-12-01T00:00:00Z&endTime=2026-12-02T00:00:00Z
```

With no vault selection the feed includes all broker activity. Supply up to 100 distinct vault account IDs to select vaults. Set `includeBrokerEvents` to include events without a vault. Filter by entity kind, action, inclusive start time or exclusive end time. The REST query takes RFC 3339 strings in `startTime` and `endTime`, including fractional seconds. The newest events come first. Pages default to 50 events and allow up to 200. Pass `nextPageToken` as `pageToken` with the same broker, member and filters until the token is empty.

## Migration

Existing clients require no changes.
