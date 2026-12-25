---
services:
  - swap.quickswap.v1.QuickSwapExplorerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Quick Swap Explorer now includes up to 64 `violations` in REST problems when
`ListCompletedQuickSwaps` rejects a request during validation. Clients can
identify the affected fields and rules without parsing `detail`.

## How clients use it

The page size defaults to 50 and cannot exceed 100. Both requests below
exceed that limit.

```bash
curl 'https://<api-host>/v1/quickswap/explorer/quickswaps?limit=101'
curl 'https://<api-host>/swap.quickswap.v1.QuickSwapExplorerService/ListCompletedQuickSwaps' \
  -H 'Content-Type: application/json' -d '{"limit":101}'
```

The REST response keeps HTTP 400 and `INVALID_ARGUMENT`. Its `violations`
array includes an entry with `fieldPath` set to `limit`, `ruleId` set to
`uint32.lte`, and a human-readable `message`. Match on `ruleId` and use
`fieldPath` to highlight the input.

## Migration

None. The array was already optional in the REST schema. ConnectRPC
responses are unchanged.
