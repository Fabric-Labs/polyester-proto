---
services:
  - integrators.v1.IntegratorRegistrationService
  - integrators.v1.IntegratorApprovalService
kind: added
breaking: false
wire_compatible: true
---

## What and why

A new package, `integrators.v1`, lays the groundwork for integrator fees
(Polyester Partners). An integrator is a trading app, bot platform or broker
whose main account registers an integrator profile. Once an account approves
it, the integrator may add its own fee, on top of Polyester's fee, to the spot
orders it places for that account, up to the maximum the account approved
(at most 0.5 % of a fill).

This change adds the consent side only. No order can name an integrator yet,
so nothing is charged. **Every RPC of the package is hidden until the
reporting slice (S4)**: the RPCs stay out of the public reference and public
OpenAPI paths, and their messages are generated for SDKs ahead of time.

- `IntegratorRegistrationService`: `RegisterIntegrator`,
  `GetIntegratorProfile`, `UpdateIntegrator` (field mask with
  `expected_revision`), `DeregisterIntegrator`. These need the main account's
  own website session. Changes need an MFA-elevated session.
- `IntegratorApprovalService`: `GetIntegrator`, `ApproveIntegratorFee`,
  `RevokeIntegratorFee`, `ListIntegratorFeeApprovals`. A new approval, or a
  higher maximum, needs a fresh step-up proof. A lower maximum and a
  revocation need only the session. An account holds at most 10 approvals.
- `IntegratorErrorCode` and `IntegratorErrorDetail` carry the domain
  refusals.
- `auth.v1.PolicyAction` gains `READ_INTEGRATOR_FEE_APPROVALS` (54), a
  main-account API-key permission that opens `ListIntegratorFeeApprovals`.

## How clients use it

Hidden until S4. Once it is published, a consent page reads the integrator and
approves it with a fresh step-up proof in `X-Auth-Step-Up`:

```http
POST /integrators.v1.IntegratorApprovalService/GetIntegrator
{"integratorId": "acc_…"}

POST /integrators.v1.IntegratorApprovalService/ApproveIntegratorFee
X-Auth-Step-Up: <fresh step-up token>
{"accountId": "acc_…", "integratorId": "acc_…", "maxFeeTenthBps": 100}
```

`max_fee_tenth_bps` is in tenths of a basis point of each fill's fee basis,
from 1 to 500. Approvals are listed oldest integrator ID first. There is no
pagination: an account has at most 10.

## Migration

None: the package is new, and the policy action is a new enum value.
