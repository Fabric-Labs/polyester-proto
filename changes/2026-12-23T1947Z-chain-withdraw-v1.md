---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

A withdrawal that still needs the user's second factor now says so over REST.
`POST /v1/chain/trading-withdraws:wallet` and
`POST /v1/chain/trading-withdraws:wallet-batch` answer it with the problem code
`AUTH_MFA_ELEVATION_REQUIRED` or `AUTH_STEP_UP_REQUIRED`. Before, they answered
`PERMISSION_DENIED`, which reads as a call the user may never make. HTTP stays
403 and the text in `detail` stays.

Over ConnectRPC these refusals carry the `auth.v1.AuthErrorDetail` alone, with
the same code. The `chain.withdraw.v1.ErrorDetail` with
`ERROR_CODE_PERMISSION_DENIED` that came with it is gone. This also holds for a
missing step-up on `SetAutoWithdrawRule` and `SetAutoWithdrawRuleEnabled`.

A step-up proof that was used or claimed by another request already answered its
own code, and still does.

## How clients use it

| Code | What to do |
| --- | --- |
| `AUTH_MFA_ELEVATION_REQUIRED` | Let the user complete an MFA challenge for the session, then send the same request again |
| `AUTH_STEP_UP_REQUIRED` | Get a fresh step-up proof, then send the same request again with it |
| `PERMISSION_DENIED` | The caller may not make this withdrawal. A second factor does not change that |

```http
POST /v1/chain/trading-withdraws:wallet

HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "https://polyester.dev/problems/auth-mfa-elevation-required",
  "title": "Recent MFA Required",
  "status": 403,
  "detail": "MFA session elevation required",
  "code": "AUTH_MFA_ELEVATION_REQUIRED"
}
```

The same refusal on
`/chain.withdraw.v1.WithdrawService/CreateWalletTradingWithdraw`:

```json
{
  "code": "permission_denied",
  "message": "MFA session elevation required",
  "details": [
    {
      "type": "auth.v1.AuthErrorDetail",
      "debug": { "code": "AUTH_MFA_ELEVATION_REQUIRED" }
    }
  ]
}
```

These calls take a session token only. A client that uses an API key sees no
change.

## Migration

1. Over REST, start the MFA challenge or the step-up on the two codes above, not
   on `PERMISSION_DENIED` or on the text.
2. Over ConnectRPC, read these two codes from `auth.v1.AuthErrorDetail`. Do not
   expect a `chain.withdraw.v1.ErrorDetail` beside it.
