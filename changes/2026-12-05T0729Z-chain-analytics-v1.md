---
services:
  - chain.analytics.v1.ChainAnalyticsService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`GetZippedAssetSupply`, `GetZippedAssetSupplyGroup` and `GetUnifiedAssetBalances`
return their value columns on a dense grid of buckets. Before this change a
bucket with no recorded value was left out, while the response carried no
per-value timestamps, so a 1m read could return fewer values than the buckets
between `start_ts_sec` and `end_ts_sec`, and every value after the first gap
belonged to a later bucket than its position suggested. A group read could
also fail when its routes lacked different buckets.

Now:

- `start_ts_sec` is the window's start rounded down to a multiple of the bucket
  duration, and `end_ts_sec` the window's inclusive end (the time of the
  request when omitted) rounded down the same way. Buckets are aligned to UTC.
- `points` is `(end_ts_sec - start_ts_sec) / bucket duration + 1`, and every
  value column holds exactly `points` values: value `i` is the bucket that
  starts at `start_ts_sec + i * bucket duration`. Every series of a group read
  shares that grid.
- Supply and balance are levels. Each value is the level at the end of its
  bucket (at the window's end for the last bucket): a bucket with no new
  record repeats the level before it, including the last one recorded before
  the window, and a bucket with no record at or before it is `0`.

No field, message or RPC changes.

## How clients use it

The calls are unchanged, over ConnectRPC and REST
(`GET /v1/chain/analytics/zipped-asset-supply`,
`GET /v1/chain/analytics/zipped-asset-supply/group`,
`GET /v1/chain/analytics/unified-asset-balances`). Place value `i` of any
column at `start_ts_sec + i * bucket`:

```http
POST /chain.analytics.v1.ChainAnalyticsService/GetZippedAssetSupply
{"zippedAssetId": 248, "range": "DAY_1", "bucket": "1m",
 "startTsSec": 1796108400, "endTsSec": 1796194800}
```

This window returns `startTsSec` 1796108400, `endTsSec` 1796194800 and
`points` 1441, with 1,441 values in `totalSupplyQ`. At `5m` it returns 289.

A 20-minute read at `1m`, `"startTsSec": 1796157600, "endTsSec": 1796158800`,
returns `points` 21, one value per minute from 20:40 to 21:00 UTC. A minute
with no new record, such as 20:48, repeats the minute before it.

## Migration

None for clients that already placed value `i` at `start_ts_sec + i * bucket`:
their charts now line up. A client that worked around missing buckets, for
example by matching values to separately read timestamps, can drop that
workaround.
