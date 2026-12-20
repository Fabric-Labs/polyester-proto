---
services:
  - chain.lifecycle.v1.LifecycleReadService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`ListFlows` and `ListAccountFlows` take an optional time range, so a client
can read the flows of a given period: `start_ms` and `end_ms`, in
milliseconds since epoch (UTC), on the timestamp `order_by` selects (the
latest activity by default, or the start). Both bounds are inclusive. A
bound that is omitted or 0 does not bound the list, so requests without
them list as before. A start after the end is refused as an invalid
argument. A page token is bound to the range it was issued for.

Both lists also change how they answer while a flow's latest state is
still reaching one of the stores. Each flow now lists only by its latest
state, whatever the range, page size or scope:

- A flow is listed once. Before, paging one flow at a time could return a
  flow twice: `[A]`, `[B]`, `[A]`. Now it returns `[A]`, `[B]`.
- `LIST_OPEN_ONLY` no longer returns a flow that has already ended. Before,
  it could return it as still open. To know, it now also reads the ended
  flows' records, so it answers `UNAVAILABLE` (REST `503`) while they are
  temporarily unavailable, as the other scopes already did; retry.
- The range, the scope (`LIST_OPEN_ONLY`, `LIST_TERMINAL_ONLY`) and
  `flow_states` all select a flow by the state the list returns for it.
  Ordered by start (`ORDER_BY_STARTED_AT`), a flow sits at the start of that
  state, the earliest recorded one when two records of one state differ.
  Before, a flow whose start was corrected could list twice, at both starts,
  match a range or scope by a superseded state, or show an outcome already
  replaced by a later one.
- A page is empty only at the end of the list. Before, a page could be empty
  with a `next_page_token` while flows remained, or could end the list early
  when the first flows it read had moved on.

## How clients use it

```http
POST /chain.lifecycle.v1.LifecycleReadService/ListAccountFlows
{"startMs": "1764547200000", "endMs": "1767225599999", "limit": 100}

GET /v1/chain/account-flows?startMs=1764547200000&endMs=1767225599999&limit=100
GET /v1/chain/flows?startMs=1764547200000&orderBy=STARTED_AT
```

Page with `next_page_token` while it is non-empty, sending the same range.

## Migration

None: the fields are new and optional, and the corrected answers need no
change: a client that dropped duplicate flows or skipped empty pages keeps
working. Clients that will read long periods
should start sending a range of at most 31 days per call now, stepping back
window by window; a later change limits each call to such a window.
