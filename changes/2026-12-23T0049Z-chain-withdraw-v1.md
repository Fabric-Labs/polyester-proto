---
services:
  - chain.withdraw.v1.WithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

`CreateTradingWithdraw` and `CreateWalletTradingWithdraw` answered
`ERROR_CODE_INTERNAL_ERROR` when the service lost track of a withdrawal it was
saving. That withdrawal may have been accepted. Send the same request again with
the same idempotency key, never with a new one.

The retry of an accepted withdrawal had the same problem while the service
could not read the wallet or API-key binding: it answered
`ERROR_CODE_WALLET_BINDING_INVALID` or `ERROR_CODE_API_KEY_BINDING_INVALID`.
`CreateWalletTradingToFundingBatch` answered the wallet code too.

The answer is now `ERROR_CODE_SERVICE_UNAVAILABLE` (ConnectRPC `unavailable`,
REST HTTP 503) in all these cases. No code is added. A binding that does not
exist or is invalid keeps its own code, as do all other refusals.
`ERROR_CODE_INTERNAL_ERROR` stays for unexpected server errors.

## How clients use it

Requests are unchanged. The answer over ConnectRPC:

```http
POST /chain.withdraw.v1.WithdrawService/CreateTradingWithdraw
{"payload": {"action": "TO_FUNDING", "assetId": 1, "amountE18": {"lo": "1000000000000000000"}, "deadlineTsSec": "1798000000", "nonce": {"lo": "1"}, "idempotencyKey": "withdraw-1"}, "payloadSignature": "<base64 signature>"}
```

```json
{"code": "unavailable", "message": "The request cannot be served right now, or the outcome of a withdrawal or batch is not known yet. Send the same request again with the same idempotency key, never with a new one.", "details": [{"type": "chain.withdraw.v1.ErrorDetail", "value": "CAY", "debug": {"code": "ERROR_CODE_SERVICE_UNAVAILABLE"}}]}
```

Send the same request again with the same idempotency key. If the first attempt
was accepted, the retry returns that withdrawal. For up to a minute it may
answer `ERROR_CODE_CONFLICT` (`aborted`) while the first attempt is still being
processed; keep retrying with the same key. Never use a new key.

## Migration

None: clients that repeat the same idempotency key after an HTTP 503 already do
the right thing.
