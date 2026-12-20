---
services:
  - chain.withdraw.v1.WithdrawService
  - transfer.v1.InternalTransferService
  - chain.guard.v1.GuardSignerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

Trading withdrawals, internal transfers, and Guard Signer actions now report
`AUTH_STEP_UP_PROOF_CONSUMED` when a fresh step-up proof has already been used.
They report `AUTH_STEP_UP_ALREADY_CLAIMED` when another request holds the proof.
These details let clients prompt for fresh verification when a proof cannot be used.

## How clients use it

Send the fresh proof in the `X-Auth-Step-Up` header when an operation requires
fresh step-up. For example, call Guard Signer rotation with a fresh proof.

```http
POST /chain.guard.v1.GuardSignerService/RotateGuardSignerWallet
Content-Type: application/json
X-Auth-Step-Up: <fresh-proof>

{}
```

ConnectRPC returns `permission_denied` with the precise code in
`auth.v1.AuthErrorDetail`. REST returns HTTP 403 with the same code in the
problem body on the wallet withdrawal and internal transfer routes, including
their batch endpoints.

## Migration

Existing request payloads and headers continue to work. When the response
reports either proof-state code, complete a fresh step-up before retrying the
operation.
