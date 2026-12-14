---
services:
  - chain.withdraw.v1.AutoWithdrawService
kind: added
breaking: false
wire_compatible: true
---

## What and why

A fixed rule requests a net amount per destination and pays the network fee on top. The recipient receives exactly the requested amount, never less. In the rare case where the fee falls between signing and execution, the recipient receives up to one fee more. A short balance skips the whole payout.

## How clients use it

Send a fresh step-up proof with `/chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRule`. The following Connect JSON requests one unit of an asset to a previously whitelisted address.

```json
{"schedule":{"cadence":"DAILY","minuteOfDay":540},"fixed":{"destinations":[{"target":{"assetId":7,"destinationChainId":"8453","destinationAddress":"0x2222222222222222222222222222222222222222"},"amountE18":{"lo":"1000000000000000000"}}]}}
```

In REST, use `PUT /v1/auto-withdraw/rules` with `amount: "1"` in place of `amountE18`. Set one payout mode per rule, with one to 32 destinations and one destination per asset. Fixed rules pay in kind. The amount must be a whole destination unit and its sum with the current fee must reach the route minimum. The corresponding refusal details carry the unit or minimum net amount. Each fixed step reports the requested amount alongside the gross debit and settled fee.

## Migration

Existing sweep requests continue to work.
