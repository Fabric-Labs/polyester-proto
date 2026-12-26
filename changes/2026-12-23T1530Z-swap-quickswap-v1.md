---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The documentation of `QuickSwapReason.ENVIRONMENT_RESET` (32) no longer says
the reason is devnet only. A scheduled environment reset can happen on any
network, announced in advance, and a QuickSwap it interrupts before
settlement reads `CLOSED` with reason `ENVIRONMENT_RESET`. No field, value or
wire behavior changes: the value already exists and keeps its meaning.

## How clients use it

Treat `ENVIRONMENT_RESET` as a terminal reason on every network. For an
uncredited deposit marked `RETURN_ONLY`, only `RETURN_COMPLETED` in
`direct_return` confirms a return to `return_address`. Funds already credited
are held: recover them through Polyester broker support with the `swap_id`.

A QuickSwap a reset interrupted reads, for example, from
`/swap.quickswap.v1.QuickSwapService/GetQuickSwap`:

```json
{"quickSwap": {"swapId": "1234", "status": "CLOSED", "reason": "ENVIRONMENT_RESET", "isTerminal": true}}
```

## Migration

None: the enum value is unchanged. A client that assumed the reason could
only appear on devnet should handle it as a normal terminal reason.
