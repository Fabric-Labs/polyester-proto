---
services:
  - chain.lifecycle.v1.LifecycleReadService
  - swap.quickswap.v1.QuickSwapService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A deposit that Zipper returns directly, without crediting it, now ends its
lifecycle flow. This includes a Quick Swap deposit that reached its address
after the address took its one deposit, and other deposits listed with a
`direct_return`. Until now such a flow stayed open at `FLOW_STEP_SOURCE`
after the return completed, so the flow never showed that the funds went back.

Once the return is complete, the flow ends with state `STATE_REFUNDED` and
step `FLOW_STEP_REFUNDED`. The step's transaction is the return transaction on
the deposit's network. The step carries no `amount_e18`, as for a deposit
returned after compliance screening, because the amount paid back is not
reported. The flow stays open while the return is pending or held. No message,
field or enum value changes: only the comments of `FlowStepView.amount_e18` and
`Deposit.flow_id` describe the new case.

## How clients use it

Read the flow as before. A Quick Swap deposit's `flow_id` and its
`direct_return` now agree: when `direct_return.state` is `RETURN_COMPLETED`,
the flow ends `FLOW_STEP_REFUNDED` with `direct_return.tx_hash` as the step's
transaction.

```http
GET https://<api-host>/v1/chain/flows/{flow_id}
```

```http
POST https://<api-host>/chain.lifecycle.v1.LifecycleReadService/GetFlowById
Content-Type: application/json

{"flowId": "flow_..."}
```

## Migration

None: `STATE_REFUNDED` and `FLOW_STEP_REFUNDED` already end deposit flows
returned after compliance screening, so a client that handles them needs no
change. A client that waited on such a flow while it stayed open now sees it
end.
