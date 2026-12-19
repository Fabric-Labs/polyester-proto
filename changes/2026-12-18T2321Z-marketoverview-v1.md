---
services:
  - marketoverview.v1.MarketOverviewService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`MarketOverview` gains `version` (field 26, `uint64`), the change version of the row. A client that loads the market overview list and applies the stream rows it buffered while the list loaded can now order each buffered row against the list's row for the same market. Until now nothing ordered them: `last_trade_ts_ns` moves only on trades and is 0 before the first one, and the stream's `ts_ns` belongs to a whole batch. So an older buffered row could overwrite a newer listed row (an older price band, for example), or a real non-trade update could be dropped.

- Every change to the row's values gives the row a strictly greater version: a trade, the top of book, the index price, the 24h, rolling-window and USD volume values, the listing time, and the price band appearing, changing, being confirmed again or lapsing. Sparklines are the one exception, because only the list carries them.
- A row sent again unchanged keeps its version. Versions are not contiguous.
- The list response and the market overview stream carry the same version for the same row values.
- Never 0. A row is versioned from the moment it is listed.

## How clients use it

Read `version` on each row of the list and of every stream batch:

```json
POST /marketoverview.v1.MarketOverviewService/ListMarketOverview
{"symbolId": [1]}
```

REST: `GET /v1/spot/markets/overview?symbols=BTC-USDT` returns it as `version`, an unsigned 64-bit decimal string. ConnectRPC JSON also renders it as a decimal string.

To merge: subscribe to the stream first and buffer its rows, load the list, then apply each buffered row only when its version is strictly greater than the version of the row you hold for that market. After the merge, apply stream rows as they arrive, with the same rule.

## Migration

None: the field is new, and the wire and JSON shapes are otherwise unchanged. Clients that merged by `last_trade_ts_ns` should compare `version` instead.
