---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - auth.v1.MFAService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

When an auto-withdraw create, update, or enable is refused because the step-up
proof was already used, Connect returns `permission_denied` with
`AUTH_STEP_UP_PROOF_CONSUMED` in the error detail and REST returns HTTP 403 with
that code. A missing or invalid proof on REST now returns HTTP 403 with
`AUTH_STEP_UP_REQUIRED`. REST previously returned `PERMISSION_DENIED` for that
refusal. When another request has already claimed the proof, REST returns HTTP
403 with `AUTH_STEP_UP_ALREADY_CLAIMED`.

An identical create retry with the same proof returns the rule while it exists.
After deletion it returns `AUTH_STEP_UP_PROOF_CONSUMED`, where the retry
previously returned the deleted rule.

## How clients use it

Send a session token and pass the fresh proof in `X-Auth-Step-Up`. This example
creates a daily rule at 09:00 UTC. Connect expresses amounts in 18-decimal
integer units. REST uses decimal amounts in asset units.

```http
POST /chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRule
Authorization: Bearer <session-token>
X-Auth-Step-Up: <fresh-proof>
Content-Type: application/json
{"schedule":{"cadence":"DAILY","minuteOfDay":540},"sweep":{"destinations":[{"target":{"assetId":7,"destinationChainId":"8453","destinationAddress":"0x2222222222222222222222222222222222222222"},"minAmountE18":{"lo":"1000000000000000000"},"maxAmountE18":{"lo":"12000000000000000000"}}]}}
```

```http
PUT /v1/auto-withdraw/rules
Authorization: Bearer <session-token>
X-Auth-Step-Up: <fresh-proof>
Content-Type: application/json
{"schedule":{"cadence":"DAILY","minuteOfDay":540},"sweep":{"destinations":[{"target":{"assetId":7,"destinationChainId":"8453","destinationAddress":"0x2222222222222222222222222222222222222222"},"minAmount":"1","maxAmount":"12"}]}}
```

To update a rule, include its `ruleId` and current `expectedVersion` in the
same call. To enable it, call
`/chain.withdraw.v1.AutoWithdrawService/SetAutoWithdrawRuleEnabled` or
`PUT /v1/auto-withdraw/rules/{rule_id}/enabled` with the current
`expectedVersion` and `enabled: true`.

## Migration

1. On REST, handle `AUTH_STEP_UP_REQUIRED` and `AUTH_STEP_UP_ALREADY_CLAIMED`
   in the branch that prompted for a fresh step-up on a proof-related
   `PERMISSION_DENIED`. Send the request with the new proof.
2. On `AUTH_STEP_UP_PROOF_CONSUMED`, discard the old proof. Complete a fresh
   step-up before sending the intended change again. This applies when creating
   a replacement after deletion.
