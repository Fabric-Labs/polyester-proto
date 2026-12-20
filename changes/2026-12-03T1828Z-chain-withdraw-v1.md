---
services:
  - chain.withdraw.v1.WithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A wallet can move up to 100 amounts from one Trading account to Funding accounts in one atomic batch. Previously the maximum was 10.

## How clients use it

Send 1 to 100 ordered legs using the existing request and wallet signature format. The response returns each leg in request order.

On both REST and Connect, a batch weighs `ceil(legs / 10)` units of the account's `withdraw_submit` budget. The bucket holds 10 units and refills at 10 units per minute. A 100-leg batch consumes a full bucket, which refills in about one minute. Full batches can therefore sustain about 100 legs per minute when no other withdrawals use the budget. A single withdrawal costs one unit. Replaying a completed batch with its original idempotency key and payload is free.

```http
POST /chain.withdraw.v1.WithdrawService/CreateWalletTradingToFundingBatch
Content-Type: application/json

{
  "legs": [{"assetId": 7, "amountE18": {"lo": "500000000000000000"}}],
  "deadlineTsSec": "<unix timestamp within the next 15 minutes>",
  "nonce": {"lo": "123"},
  "idempotencyKey": "funding-batch-123",
  "signerWallet": "<wallet address>",
  "payloadSignature": "<base64 signature over the ordered batch>"
}
```

The equivalent REST route is `POST /v1/chain/trading-withdraws:wallet-batch`. A REST leg such as `{"assetId":7,"amount":"0.5"}` credits the source account's own Funding account. The corresponding Connect leg above uses `amountE18` in 18-decimal units.

## Migration

None. Existing requests and wallet signatures remain valid under the same rules.
