---
services:
  - chain.lifecycle.v1.LifecycleReadService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`ListFlows` and `ListAccountFlows` page through the whole flow history when
the request is in last-activity order, the default, and has no start. Since
the 31-day range limit was introduced, a request without `start_ms` read the
7 days before its end and its page tokens stopped there, so an account whose
last flow was older looked empty. Now an omitted `start_ms` means no lower
bound: keep sending `next_page_token` back and the pages lead through all of
the flows, across quiet periods of any length. `ListTransfers`,
`GetOrderHistory` and `GetUserTrades` changed the same way before.

No field, message or error code changes. What changes is what the server
returns:

- **Last-activity order, no `start_ms`:** the list covers everything up to
  the end. `SORT_NEWEST` starts at the most recently active flow, and
  `SORT_OLDEST` at the first flow, not at the oldest flow of the last 7
  days.
- **Started-at order (`ORDER_BY_STARTED_AT`):** unchanged. Without
  `start_ms` it reads the 7 days before the end.
- **`start_ms` set:** unchanged. The range is at most 31 days, a longer one
  is refused with `ERROR_CODE_TIME_RANGE_TOO_LONG`, and page tokens stay
  inside the range.
- **End of the list:** only an empty `next_page_token` ends it.
- **End of the range:** the first page fixes it. With `end_ms` omitted it is
  the time of the first page, so flows active after it are not added to the
  list while you page.
- **Page tokens issued before this change** for a request in last-activity
  order without `start_ms` are refused with `ERROR_CODE_PAGE_TOKEN_INVALID`,
  like any token the request cannot continue.

## How clients use it

Send the first request without a `page_token`, then send each
`next_page_token` back with the same filters until it comes back empty.

```http
POST /chain.lifecycle.v1.LifecycleReadService/ListAccountFlows
{"limit": 100}

POST /chain.lifecycle.v1.LifecycleReadService/ListAccountFlows
{"limit": 100, "pageToken": "<next_page_token of the page before>"}

GET /v1/chain/account-flows?limit=100
GET /v1/chain/account-flows?limit=100&pageToken=<nextPageToken of the page before>
GET /v1/chain/flows?limit=100
```

To read one period only, set both bounds, at most 31 days apart, in
milliseconds since the Unix epoch:

```http
POST /chain.lifecycle.v1.LifecycleReadService/ListAccountFlows
{"limit": 100, "startMs": "1796083200000", "endMs": "1798761599999"}

GET /v1/chain/account-flows?limit=100&startMs=1796083200000&endMs=1798761599999
```

## Migration

None required. One thing to check: a client that relies on a request without
`start_ms` returning only the last 7 days must now send `start_ms`, or it
pages through every flow.

A client that stepped 31-day ranges back by hand keeps working. It can drop
that loop by omitting `start_ms` in last-activity order. A page token stored
from before this change is refused once: request the first page again.
