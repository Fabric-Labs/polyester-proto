---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`ListQuickSwaps` can find changes to older QuickSwaps, including a change
from `EXPIRED` to `HELD`. Each `QuickSwapSummary` includes the same
`version` as the full QuickSwap. Several changes can appear as one current
state.

## How clients use it

For the first poll, omit `updatedAfter`. For later polls, supply the last
update time saved after a complete poll. Use a broker API key or a member
session. A complete sync requires `OLDEST_UPDATED_FIRST` on every poll.
Omit status, creation time and vault filters. A status filter can hide a
reopened QuickSwap. Changing the broker's default vault can add a swap to
a vault filter without changing its `updatedAt`.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListQuickSwaps
Content-Type: application/json

{"broker":"acme","order":"OLDEST_UPDATED_FIRST","updatedAfter":"2026-12-15T10:00:00.123456Z"}
```

```http
GET /v1/quickswap/brokers/acme/quickswaps?order=OLDEST_UPDATED_FIRST&updatedAfter=2026-12-15T10:00:00.123456Z
```

The default order is newest creation first. Either the update order or
`updatedAfter` limits results to updates older than 30 seconds. Changes may
take longer to appear. The lower bound is exclusive. Pages default to 100
entries and allow up to 200.

Pass each `nextPageToken` as `pageToken` with the same filters and order.
Compare versions for each `swapId` and keep the newest. Several swaps can
share one timestamp. Only after processing all pages, save the last
`updatedAt` with full precision. Keep the prior checkpoint on an empty
poll or an interrupted poll. Start the next poll without a page token.

On `UNAVAILABLE` (HTTP 503), retry the same page with the same page token,
filters and order. Keep the previous checkpoint until the poll completes.

## Migration

None. Clients that omit both options keep the original ordering and visibility.
