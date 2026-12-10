---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The QuickSwap contract now discloses what the direct return of a token deposit
to a used or retired address deducts. No message, field or enum value changes.

For a `RETURN_ONLY` deposit with reason `DEPOSIT_ADDRESS_ALREADY_USED` (the
address already accepted its one eligible deposit) or
`DEPOSIT_ADDRESS_RETIRED`, `directReturn` reports the direct return once it
is recorded. Not every deposit that is never credited has one: a deposit
blocked by its risk screen stays `ON_HOLD` with no `directReturn`. The direct
return is not guaranteed: it needs a return address, a verified receipt,
funds still held at the deposit address and a usable signing key for that
address, and otherwise stays `RETURN_HELD` with no payout.

When the direct return of a **token** deposit is paid, the source route's base
network fee is deducted twice from the deposit's amount: once as the return
fee and once as network gas compensation, both in the deposit's token units.
The fee is fixed when the return is made, so it can differ from the quote's
`RETURN_NETWORK`. With a fee of 0.72 USDT, a 10 USDT deposit returns
10 - 2 x 0.72 = 8.56 USDT. What the direct return of a network's native coin
deducts is not described yet.

The quote's contingent `RETURN_NETWORK` fee is the fee of a `RETURN` payout of
credited funds; it does not price a direct return. `Deposit.network_fee`
stays unset on such a deposit, which is never credited, and the amount returned and
its deductions are not reported yet: the return transaction
(`DepositReturn.tx_hash`) shows the amount returned. The token rule is stated
on `QuickSwapQuote.contingent_fees`, `Deposit.direct_return` and
`DepositReturn`.

## How clients use it

Read a QuickSwap's deposits as before. For a `RETURN_ONLY` deposit with
reason `DEPOSIT_ADDRESS_ALREADY_USED` or `DEPOSIT_ADDRESS_RETIRED`, once its
`directReturn` is paid (`RETURN_COMPLETED`) and the deposit is a token, its
`amount` less twice the source route's base network fee at the time of the
return is what came back; the quote's `RETURN_NETWORK` gives only an estimate of that fee. Do not
apply this rule to a native-coin deposit, and do not show a return amount
while the return is `RETURN_PENDING` or `RETURN_HELD`.

ConnectRPC:

```bash
curl -sS https://<api-host>/swap.quickswap.v1.QuickSwapService/GetQuickSwap \
  -H 'Authorization: Bearer <broker API key>' \
  -H 'Content-Type: application/json' \
  -d '{"swapId": "<swap id>"}'
```

REST:

```bash
curl -sS https://<api-host>/v1/quickswaps/<swap id> \
  -H 'Authorization: Bearer <broker API key>'
```

## Migration

None: the API's behavior is unchanged. Clients that show the quote's
`RETURN_NETWORK` fee as what the direct return of a token deposit deducts
should describe it as an estimate of one of two deductions instead.
