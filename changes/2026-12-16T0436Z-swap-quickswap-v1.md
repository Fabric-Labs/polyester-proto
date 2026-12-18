---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

QuickSwap withdrawals now identify their source deposit by transaction hash
and occurrence. The former `Withdrawal.index` and `Withdrawal.deposit_index`
fields were removed. Positions could shift between reads or refer to a
deposit outside the 50 shown.

## How clients use it

Read a QuickSwap by ID with either request.

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"swapId":"7433029815562201289"}
```

```http
GET /v1/quickswaps/7433029815562201289
```

Match each withdrawal's `depositTxHash` and `depositTxOccurrenceIndex` to
a deposit's `txHash` and `txOccurrenceIndex`. A separate return identifies
the deposit it returns. Several withdrawals can share a source. Each list
shows at most 50 entries, oldest first. When `depositsTruncated` is true,
a valid source key can have no matching entry in the response.

## Migration

Regenerate clients and remove reads of withdrawal `index` and `depositIndex`.
Use `flowId` to identify a sent withdrawal. If `depositTxHash` is absent,
there is no known single source to match. When a hash is present, treat
an omitted occurrence as zero on either side of the match.
