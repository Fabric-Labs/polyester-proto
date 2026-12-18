---
services:
  - chain.withdraw.v1.AutoWithdrawService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

When a conversion has no buyers or sellers on the required side of the order
book, the run skips that asset with `conversion_unavailable`. Its balance stays
on the account or in the vault. The run can pay other assets and the account's
next rule can proceed.

`OPEN_SWAP_LIMIT` means the conversion is waiting for a free Swap slot.
Retries stop when the placement window closes. The window starts when the run
sizes the conversion and lasts for the rule's TWAP duration (five minutes by
default), even for a market conversion. A failed quote or a window that closes
before a Swap can be placed can also result in `conversion_unavailable`.
The window does not cancel a Swap that has already started.

## How clients use it

Preview the account's rules with one request. Omit the subaccount ID for the
root account.

```http
POST /chain.withdraw.v1.AutoWithdrawService/PreviewAutoWithdrawRuns
{}
```

```http
GET /v1/auto-withdraw/previews
```

For broker vaults, replace `example` with the broker name. Vaults are returned
in creation order, 20 per page by default and up to 200. Pass the next page
token with the same broker and vault filter to continue.

```http
POST /swap.quickswap.v1.QuickSwapBrokerService/ListUpcomingPayouts
{"broker":"example"}
```

```http
GET /v1/quickswap/brokers/example/upcoming-payouts
```

In a preview, `conversion_unavailable` means the conversion cannot be quoted
now. Show the remaining estimates. A later run may get a quote.

## Migration

None. The request and response formats and reason values are unchanged.
