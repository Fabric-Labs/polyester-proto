---
services:
  - swap.quickswap.v1.QuickSwapExplorerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`GetReferralCodeStatus` checks whether a QuickSwap referral link can refer a visitor now.
It needs no sign-in, API key or quote. The response contains only the code's status.

## How clients use it

Send the code from the referral link (the `<code>` in `https://<site>/r/<code>`) in a ConnectRPC request.

```http
POST /swap.quickswap.v1.QuickSwapExplorerService/GetReferralCodeStatus
Content-Type: application/json

{"code":"Alice-2026"}
```

Only `{"status":"CODE_STATUS_VALID"}` means the code can be used. Save the first valid code
and keep it when the visitor opens another link. Replaced codes still work while
the partner can receive credit. Leave the saved code unchanged on `CODE_STATUS_UNKNOWN`,
`CODE_STATUS_INVALID_FORMAT`, `CODE_STATUS_PARTNER_NOT_ACTIVE`, any unrecognized status or a failed call.

Codes are case-insensitive. After trimming surrounding whitespace, a code has
4 to 16 ASCII letters, digits or hyphens, with no leading, trailing or consecutive
hyphens. Inputs over 64 bytes fail with `INVALID_ARGUMENT`. If no referral program
is active, the call fails with `REFERRAL_NOT_SUPPORTED`. Calls are rate limited
per client address. On `RESOURCE_EXHAUSTED`, follow `Retry-After`.

A check reserves nothing. QuickSwap checks eligibility again at creation.

## Migration

None. This method is additive. Signed-in partners still use `CheckReferralCode`
to check whether they can claim a code.
