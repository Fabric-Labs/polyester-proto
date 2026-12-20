---
services:
  - swap.quickswap.v1.QuickSwapBrokerService
kind: removed
breaking: true
wire_compatible: false
---

## What and why

Quick Swap removes its own `STEP_UP_REQUIRED` error code. Broker member
changes, ownership transfers, key creation, member key rotation, key
revocation, and payout address allowlist changes use the shared auth codes.
`AUTH_STEP_UP_REQUIRED` means the proof is missing or invalid.
`AUTH_STEP_UP_PROOF_CONSUMED` means the proof was used.
`AUTH_STEP_UP_ALREADY_CLAIMED` means another request holds the proof.

## How clients use it

Send a member session and a proof from a fresh MFA step-up in
`X-Auth-Step-Up`. For example, create a broker key over ConnectRPC.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/CreateKey
Content-Type: application/json
X-Auth-Step-Up: <fresh-step-up-proof>

{"broker":"acme","label":"operations"}
```

For REST, use `POST /v1/quickswap/brokers/acme/keys` with
`{"label":"operations"}` and the same headers. The three refusals return
ConnectRPC `permission_denied` or REST HTTP 403. An unavailable verifier
returns ConnectRPC `unavailable` or REST HTTP 503.

## Migration

Replace matches on the removed Quick Swap `STEP_UP_REQUIRED` with
`AUTH_STEP_UP_REQUIRED`. For `AUTH_STEP_UP_REQUIRED` or
`AUTH_STEP_UP_PROOF_CONSUMED`, complete a fresh step-up and send the request
with the new proof. For `AUTH_STEP_UP_ALREADY_CLAIMED`, let the earlier
request finish or retry it with the same idempotency key if one was used.
