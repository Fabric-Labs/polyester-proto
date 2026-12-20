---
services:
  - chain.lifecycle.v1.LifecycleReadService
kind: changed
breaking: true
wire_compatible: false
---

## What and why

Flow lists can now select several kinds and several states in one request. A flow must match a selected kind, a selected state within the scope, and the other active filters. Each response row still has a single `flowKind`.

## How clients use it

```http
POST /chain.lifecycle.v1.LifecycleReadService/ListFlows
Content-Type: application/json

{"flowKinds":["KIND_DEPOSIT","KIND_WITHDRAW"],"flowStates":["STATE_PENDING_SOURCE","STATE_FAILED"],"scope":"LIST_ALL"}
```

```http
GET /v1/chain/flows?flowKinds=DEPOSIT,WITHDRAW&flowStates=PENDING_SOURCE&flowStates=FAILED&scope=ALL
```

Send the same filters on the authenticated `/chain.lifecycle.v1.LifecycleReadService/ListAccountFlows` or `GET /v1/chain/account-flows`. An empty list selects all values allowed by the scope. An open-only query for failed flows returns an empty page. Unspecified and unknown enum values are invalid.

Each filter list accepts up to 100 entries, including duplicates. Pages default to 100 flows (maximum 500), newest activity first. Pass the next page token with the same filters, account and ordering. Reordering or repeating filter values is valid.

## Migration

For `ListFlows` and `ListAccountFlows`, replace scalar `flowKind` and `flowState` with `flowKinds` and `flowStates` arrays. Wrap a single selection in an array. For no selection, omit the field or send `[]`. On REST, replace `flowKind` and `flowState` with `flowKinds` and `flowStates`. Repeat the key or join its values with commas. The old query keys return HTTP 400. At cutover, discard saved page tokens and restart pagination from the first page.
