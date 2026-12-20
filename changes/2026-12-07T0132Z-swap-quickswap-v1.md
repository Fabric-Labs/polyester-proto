---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`swap.quickswap.v1.ErrorCode` gains `AFFILIATE_VAULT_DISABLED` (59).
`QuoteQuickSwap` and `CreateQuickSwap` return it, with Connect code
`FAILED_PRECONDITION` (REST `400`), when an affiliate names an affiliate vault
of the calling broker that is disabled
(`QuickSwapBrokerService.SetVaultStatus` set it to `VAULT_DISABLED`). Nothing
is bound to the idempotency key.

Until now a disabled vault of the broker was refused with
`AFFILIATE_VAULT_UNKNOWN`, the same code as a mistyped ID, so an integration
could not tell its operator whether to enable the vault or fix the configured
ID. The new code names the first case.

Only the broker that owns the vault receives the new code. An unknown ID,
another broker's vault (enabled or disabled) and the broker's default vault
still answer `AFFILIATE_VAULT_UNKNOWN`, with one identical reply for all of
them, so no broker can learn whether another broker's vault exists. When a
request names both an unknown vault and a disabled vault of the broker,
`AFFILIATE_VAULT_UNKNOWN` takes precedence.

`AFFILIATE_VAULT_UNKNOWN` no longer suggests enabling a vault: its message
(Connect `message`, REST `detail`) now asks to correct the ID or create the
vault, and the API reference titles it "Affiliate vault not found" (was
"Affiliate vault not active"). Code, status and `ErrorDetail` are unchanged.
Over REST, both affiliate errors are titled with the HTTP status text
(`Bad Request`); branch on `code`.

QuickSwap domain errors over REST now always list their members in one order
(`type`, `title`, `status`, `detail`, `code`, then `swapId`,
`minDepositAmount`, `maxDepositAmount` when set), so equal errors have
byte-identical bodies.

## How clients use it

Nothing new to call: handle the new code where quote and create errors are
handled.

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/QuoteQuickSwap \
  -H 'Content-Type: application/json' -H 'Authorization: Bearer <broker-api-key>' \
  -d '{"terms": {...}, "affiliates": [{"accountId": "<disabled vault ID>", "bps": 20}]}'
# 400 / failed_precondition, ErrorDetail.code AFFILIATE_VAULT_DISABLED
```

REST: `POST /v1/quickswaps:quote` and `POST /v1/quickswaps` answer `400` with
a problem body whose `code` is `AFFILIATE_VAULT_DISABLED`.

Recovery: enable the vault with `QuickSwapBrokerService.SetVaultStatus`
(`VAULT_ACTIVE`), or remove the affiliate, then repeat the request. Enabling
takes effect for the next request.

## Migration

None required: the change is additive. A client that matches the old
`AFFILIATE_VAULT_UNKNOWN` message text should match the code instead. A client that maps
`AFFILIATE_VAULT_UNKNOWN` to "enable or create the vault" should map
`AFFILIATE_VAULT_DISABLED` to "enable the vault" and keep
`AFFILIATE_VAULT_UNKNOWN` for "correct the ID or create the vault". A client
that does not know the new value still sees `FAILED_PRECONDITION` / `400`.
