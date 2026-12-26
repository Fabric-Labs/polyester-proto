---
services:
  - chain.withdraw.v1.WithdrawService
  - chain.withdraw.v1.AutoWithdrawService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

Every method of `chain.withdraw.v1.WithdrawService` and
`chain.withdraw.v1.AutoWithdrawService` now lists the error codes it can
return, and the API reference shows them for each call with an example. Before,
the reference showed only the generic errors for each call.

Six values of `chain.withdraw.v1.ErrorCode` that no call ever returned are
removed: `ERROR_CODE_INVALID_ACTION` (10), `ERROR_CODE_SIGNATURE_REQUIRED` (21),
`ERROR_CODE_SIGNATURE_SCHEME_UNSUPPORTED` (22),
`ERROR_CODE_SIGNER_WALLET_INVALID` (23), `ERROR_CODE_CHAIN_METADATA_UNAVAILABLE`
(34) and `ERROR_CODE_NOT_FOUND` (41). A request with an undefined action, no
signature or a malformed signer wallet returns `ERROR_CODE_INVALID_REQUEST`, as
before. What was not found has a code of its own, such as
`ERROR_CODE_SUBACCOUNT_NOT_FOUND`. Every other error keeps its code, ConnectRPC
code and HTTP status.

Three error texts are corrected, because each was wrong or incomplete for some
calls. Clients act on the code, never on the text:

- `INVALID_AMOUNT`: "An amount in the request is invalid. It may be missing, zero, malformed or too large."
- `AUTO_WITHDRAW_RULE_NAME_INVALID`: "An auto-withdraw rule's name may have up to 64 printable characters, at least one of them visible. It may not start or end with a space or contain text-direction control characters."
- `CONVERSION_SOURCE_INVALID`: "A conversion source asset is missing, unknown, listed twice or the payout asset, or the conversion lists more than 32 source assets."

Some answers of these codes carry a more specific text, as before.

## How clients use it

Read the code from the `chain.withdraw.v1.ErrorDetail` of a ConnectRPC error, or
from `code` of a REST problem. Errors of the sign-in and of MFA carry an
`auth.v1.AuthErrorDetail` instead or as well. For example, a wallet withdrawal
between the owner's own accounts on a session without recent MFA, on
`/chain.withdraw.v1.WithdrawService/CreateWalletTradingWithdraw`:

```json
{
  "code": "permission_denied",
  "message": "MFA session elevation required",
  "details": [
    {
      "type": "auth.v1.AuthErrorDetail",
      "debug": { "code": "AUTH_MFA_ELEVATION_REQUIRED" }
    },
    {
      "type": "chain.withdraw.v1.ErrorDetail",
      "debug": { "code": "ERROR_CODE_PERMISSION_DENIED" }
    }
  ]
}
```

REST (`POST /v1/chain/trading-withdraws:wallet`) answers the same refusal with
HTTP 403 and the problem code `PERMISSION_DENIED`, and a missing step-up on the
two wallet withdrawal calls alike.

Refusals of an API key itself, such as an invalid signature or an expired key,
are the same for every API and are not in these lists.

## Migration

1. Remove any handling of the six values. No call returned them, so no answer
   changes. A client that keeps a switch over the error codes compiles against
   the new SDK only once those cases are gone.
   Where a client waited on `CHAIN_METADATA_UNAVAILABLE`, `SERVICE_UNAVAILABLE`
   takes its place, with the same ConnectRPC code and HTTP 503.
2. Handle a refused action, signature or signer wallet as
   `ERROR_CODE_INVALID_REQUEST`.
3. Where a client handled `ERROR_CODE_NOT_FOUND`, handle the codes that name the
   missing resource: `ERROR_CODE_SUBACCOUNT_NOT_FOUND`,
   `ERROR_CODE_AUTO_WITHDRAW_RULE_NOT_FOUND` and
   `ERROR_CODE_AUTO_WITHDRAW_RUN_NOT_FOUND`. An unclassified miss is a server
   fault and answers `ERROR_CODE_INTERNAL_ERROR` with the ConnectRPC code
   `internal` and HTTP 500. Do not read it as a missing resource.

```ts
// Remove: a withdrawal is never refused with these codes.
case ErrorCode.INVALID_ACTION:
case ErrorCode.SIGNATURE_REQUIRED:
case ErrorCode.SIGNATURE_SCHEME_UNSUPPORTED:
case ErrorCode.SIGNER_WALLET_INVALID:
case ErrorCode.CHAIN_METADATA_UNAVAILABLE:
case ErrorCode.NOT_FOUND:
```
