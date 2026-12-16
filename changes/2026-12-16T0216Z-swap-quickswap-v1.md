---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapExplorerService
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A terminal QuickSwap can still receive updates. If a dropped or replaced
deposit confirms after expiry, the QuickSwap moves from `EXPIRED` to `HELD`.
The retirement time can move later and `address_state` can change to
`RETIRED`. Withdrawal details can be corrected, and deposit confirmations,
direct returns and the delivered USD value can change what a client sees.

A referral partner's `swap_id` links to the public Explorer record once the
QuickSwap is `COMPLETED`. Anyone can use `GetCompletedQuickSwap` to read the
deposit and payout addresses and transaction hashes.
Resets apply to Devnet only. Mainnet is never reset.

The latest valid `GetBrokerStats.end_time` is `2106-02-07T06:28:15Z`.
Request validation now enforces the same upper bound as the service.
Both `EnrollReferralPartner` and `SubmitPartnershipApplication` are available
before referral enrollment.

## How clients use it

Read one QuickSwap by ID with either request.

```http
POST /swap.quickswap.v1.QuickSwapService/GetQuickSwap
Content-Type: application/json

{"swapId":"7433029815562201289"}
```

```http
GET /v1/quickswaps/7433029815562201289
```

Poll at most once every five seconds per non-terminal QuickSwap. If it has
a deposit address, keep reading until `address_retires_at` has passed.
Compare `version` and `updated_at` to detect changes. Check `direct_return`
on each new `RETURN_ONLY` deposit. Only `RETURN_COMPLETED` confirms a return.

For `NOT_SENT`, read `unsent_amount` in base units with the token's decimals.
Treat unknown payout, skip or hold reasons as generic reasons.

## Migration

None. Valid requests are unchanged. Later broker statistics end times were
already refused and now fail field validation earlier.
