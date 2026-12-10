---
services:
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The auto-withdraw preview holds a destination's full balance when its route supply is missing, stale, or below the proposed payout. The run shows `WILL_PAY` only when at least one destination can pay. Execution checks supply again.

## How clients use it

```http
POST /chain.withdraw.v1.AutoWithdrawService/PreviewAutoWithdrawRun
Content-Type: application/json

{}
```

REST clients can call `GET /v1/auto-withdraw/preview`. For each asset, clients may show a targeted reason from `holdReason`. The values `supply_missing` and `supply_stale` mean the route needs a new sample. The value `amount_exceeds_supply` means its current supply is below the payout amount.

## Migration

Existing clients can continue reading the same fields.
