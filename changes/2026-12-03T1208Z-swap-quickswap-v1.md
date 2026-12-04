---
services:
  - swap.quickswap.v1.QuickSwapExplorerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The REST route that reads one completed QuickSwap from the Explorer now
documents its 400 answer. A swap ID that is not a QuickSwap public ID with its
`qs_` prefix, such as a bare number or another kind's ID, receives 400
`INVALID_ARGUMENT` with one field violation on `swap_id`. The Explorer error
schema now declares the `violations` array, each entry with `fieldPath`,
`ruleId` and `message`. The answer depends only on the swap ID's text, never
on whether a QuickSwap exists.

A swap ID whose value is 0 names no QuickSwap, over REST (`qs_1`) and over
ConnectRPC. It receives the same 404 `SWAP_NOT_FOUND` as every other swap ID
that no completed QuickSwap has.

## How clients use it

Read a completed QuickSwap by the `swapId` that the Explorer list returns:

```text
GET https://<api-host>/v1/quickswap/explorer/quickswaps/qs_C3CPq7c8PY
```

Over ConnectRPC, send the numeric swap ID:

```text
POST https://<api-host>/swap.quickswap.v1.QuickSwapExplorerService/GetCompletedQuickSwap
{"swapId": "18239957911229591281"}
```

REST answers:

- 200 with the QuickSwap, as the list shows it.
- 404 `SWAP_NOT_FOUND` when no completed QuickSwap has the swap ID, including
  `qs_1`, the ID of value 0, and QuickSwaps that have not completed. Every such
  answer is the same.
- 400 `INVALID_ARGUMENT` when the swap ID is not a QuickSwap public ID. Its
  one violation has `fieldPath` `swap_id` and one of these `ruleId` values:
  - `public_id.missing_kind`: no kind prefix, such as a bare number;
  - `public_id.wrong_kind`: another kind's ID, such as `acc_…`;
  - `public_id.unknown_kind`: an unknown prefix;
  - `public_id.malformed`: a `qs_` ID whose rest is not base58;
  - `public_id.out_of_range`: a `qs_` ID too large for a swap ID.

```json
{
  "type": "https://polyester.dev/problems/invalid-argument",
  "title": "Bad Request",
  "status": 400,
  "detail": "public_id.missing_kind",
  "code": "INVALID_ARGUMENT",
  "violations": [
    {"fieldPath": "swap_id", "ruleId": "public_id.missing_kind", "message": "public_id.missing_kind"}
  ]
}
```

## Migration

None. Clients that send the `swapId` from the Explorer list are unaffected.
A client that treats a 400 from this route as an error in its own input needs
no change.
