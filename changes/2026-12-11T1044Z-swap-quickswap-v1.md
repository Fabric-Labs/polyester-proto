---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.v1.SwapService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

`swap.v1.ErrorCode` gains `IDEMPOTENCY_KEY_RESERVED` (21). `CreateSwap`
refuses an otherwise valid request whose `idempotency_key` starts `aw:`, a
prefix reserved for auto-withdraw's conversions, with `INVALID_ARGUMENT`, this
code and the message
`idempotency_key must not start with the reserved prefix "aw:"`.
Before, the refusal carried no code and a message about `min_amount_out_e18`
and `quote_expires_at`, which pointed at the wrong fields. Nothing is read or
created.

`GetFeeTotals` and `GetBrokerStats` now refuse a window whose ends are far
apart with a validation error naming the field. Before, an `end_time` centuries
after `start_time`, such as `9999-12-31T23:59:59Z`, was refused with a
raw evaluation message ("integer overflow") and no violation detail.

Each window time now has a range:

- `start_time` must be after `1970-01-01T00:00:00Z`. A window starting
  exactly at the Unix epoch, accepted before, is now refused.
- `end_time` must be at or before `2262-04-11T23:47:16Z`.

Over ConnectRPC, every refusal is `INVALID_ARGUMENT` with a
`buf.validate.Violations` detail, reported under its own rule:

| Refusal | Field | Rule ID |
| --- | --- | --- |
| `start_time` at or before 1970-01-01T00:00:00Z | `start_time` | `timestamp.gt` |
| `end_time` after 2262-04-11T23:47:16Z | `end_time` | `timestamp.lte` |
| `end_time` not after `start_time` | none (message rule) | `get_fee_totals_request.window_order`, `get_broker_stats_request.window_order` |
| window longer than the period allows | none (message rule) | `get_fee_totals_request.window`, `get_broker_stats_request.window` |

The longest windows are unchanged: 366 days for `GetFeeTotals`, and for
`GetBrokerStats` 7 days for `HOUR`, 366 days for `DAY` and 3660 days for
`MONTH`. The order and length checks, which used to share the `window` rule
and one message, now have separate rules and messages: "end_time must be after
start_time", and "end_time must be at most 366 days after start_time" (or the
`GetBrokerStats` limits by period).

Over REST, each refusal is an HTTP 400 problem with `code`
`INVALID_ARGUMENT` and the violation's message in `detail`, such as
`end_time: must be less than or equal to 2262-04-11T23:47:16Z`. The problem
carries no rule ID, as for every other field violation of these routes.

## How clients use it

Choose idempotency keys that do not start with `aw:`. An otherwise valid
`/swap.v1.SwapService/CreateSwap` request whose `idempotencyKey` is, for
example, `aw:7:1` is refused `invalid_argument` with that message and a
`swap.v1.ErrorDetail` whose `code` is `IDEMPOTENCY_KEY_RESERVED`. A request
that also fails field validation, such as one without `terms`, is refused with
its `buf.validate.Violations` first and carries no such code.

Requests are unchanged:

```http
GET /v1/quickswap/brokers/acme/fee-totals?groupBy=BY_DAY&startTime=2026-11-01T00:00:00Z&endTime=2026-12-01T00:00:00Z
```

The ConnectRPC paths are `/swap.quickswap.v1.QuickSwapBrokerService/GetFeeTotals`
and `/swap.quickswap.v1.QuickSwapBrokerService/GetBrokerStats`:

```json
{"broker": "acme", "groupBy": "DAY", "startTime": "2026-11-01T00:00:00Z", "endTime": "2026-12-01T00:00:00Z"}
```

A window ending `9999-12-31T23:59:59Z` is now refused with a violation on
`end_time`: rule `timestamp.lte` over ConnectRPC, and over REST a 400 problem
whose `detail` names `end_time`.

## Migration

- Clients that send `start_time` = Unix epoch (`1970-01-01T00:00:00Z`) to
  `GetFeeTotals` or `GetBrokerStats` must send a later start, such as
  `1970-01-01T00:00:00.000000001Z`, which still covers the rest of that day.
  Windows starting before the epoch or ending after `2262-04-11T23:47:16Z` are
  refused too.
- A client that matched the old combined `window` violation on an empty or
  reversed window now receives `window_order` instead.
- A client that already avoided `aw:` idempotency keys sees no change; one
  that matched the old message for such a key reads the code instead.
