---
services:
  - chain.lifecycle.v1.LifecycleReadService
kind: added
breaking: false
wire_compatible: true
---

## What and why

Flow summaries and transaction matches expose `zipperRequestId` when a Zipper request has been observed. Use it to cross-reference a deposit or withdrawal with the corresponding Zipper request.

## How clients use it

Read `flow.summary.zipperRequestId` on a flow detail, `flows[].zipperRequestId` on a flow list, or `matches[].zipperRequestId` on a transaction lookup. Public and account-scoped reads use the same field.

```http
POST /chain.lifecycle.v1.LifecycleReadService/GetFlowById
Content-Type: application/json

{"flowId":"<flow_id>"}
```

The corresponding REST call is `GET /v1/chain/flows/{flow_id}`. The ID is an unsigned base-10 string. Keep it as text to preserve the full precision. Display `"0"` for request zero. The field is omitted before request creation and for flows without a Zipper request.

## Migration

None. Existing clients can keep reading the same responses.
