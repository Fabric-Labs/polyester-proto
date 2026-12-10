---
services:
  - swap.quickswap.v1.QuickSwapService
  - swap.quickswap.v1.QuickSwapBrokerService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

The QuickSwap contract now discloses what the direct return of a native-coin
deposit deducts, and corrects which deposits are returned directly. No
message, field or enum value changes.

**Which deposits.** The previous note on the direct return named two reasons.
There are three: a `RETURN_ONLY` deposit that was never credited, with reason
`DEPOSIT_ADDRESS_ALREADY_USED`, `DEPOSIT_ADDRESS_RETIRED` or `LATE_DEPOSIT`.
`LATE_DEPOSIT` means the deposit arrived after its funding window, as the
platform determines it. A deposit reported `RETURN_ONLY` with reason
`LATE_DEPOSIT` and never credited (`creditedAt` unset) is returned directly
like the other two, with the same conditions and deductions, and
`directReturn` reports it. A first sighting at or after the funding deadline
is a common example, but key on the reported reason and credit state, not on
a timestamp comparison. A `LATE_DEPOSIT` deposit that was credited
(`creditedAt` set) is returned through a `RETURN` withdrawal instead, with no
`directReturn`. The conditions
are unchanged: a direct return needs a return address, a verified receipt,
funds still held at the deposit address and a usable signing key for that
address, and otherwise stays `RETURN_HELD`.

**Token deposits.** Unchanged: the source route's base network fee is
deducted twice, once as the return fee and once as network gas compensation.

**Native-coin deposits.** When the direct return of a network's native coin
(such as ETH or XRP) is paid, the source route's base network fee is deducted
once, fixed when the return is first verified, plus the network cost of the
return transaction, fixed when the return is signed. Both are in the coin's
smallest unit (wei, drops, sun, lamports or satoshis):

```text
returned = deposit amount - base network fee - network cost
```

The network cost is:

- EVM networks: twice the quoted gas cost of the return transaction (gas
  limit x max fee per gas, plus the L1 fee on rollups).
- XRP Ledger: the transaction fee (at most 200 drops) plus the deposit
  address's account reserve: the base reserve plus the owner reserve for each
  object the account owns, read when the return is signed. The reserve is
  deducted on every XRP direct return, also when it is already funded.
- TRON: the bandwidth cost, plus the account activation fees when the return
  address is not activated yet.
- Solana: the fee quoted for the return transaction.
- UTXO networks such as Bitcoin: the fee estimated for the return
  transaction. Nothing is deducted for dust: a return below the network's
  dust limit fails and is not sent.

The quote's contingent `RETURN_NETWORK` fee prices a `RETURN` payout of
credited funds. For a direct return it estimates only the base network fee:
one of the two deductions for a token, the single base-fee deduction for a
native coin, and not the native coin's network cost. `Deposit.network_fee` stays unset on a
deposit that was never credited, and the amount returned and its deductions
are not reported yet: the return transaction (`DepositReturn.tx_hash`) shows
the amount returned. The rules are stated on `QuickSwapQuote.contingent_fees`,
`Deposit.direct_return` (with the network cost on each network),
`DepositReturn` and `QuickSwapReason.LATE_DEPOSIT`.

## How clients use it

Read a QuickSwap's deposits as before. A deposit's `directReturn` is set only
on a `RETURN_ONLY` deposit that was never credited, with reason
`DEPOSIT_ADDRESS_ALREADY_USED`, `DEPOSIT_ADDRESS_RETIRED` or `LATE_DEPOSIT`.
Once it is paid (`RETURN_COMPLETED`), what came back is the deposit's
`amount` less twice the source route's base network fee for a token, or less
that fee once and the return's network cost for a native coin. Both values
are fixed when the return is made. The quote's `RETURN_NETWORK` estimates the
base network fee only: one of the two deductions for a token, the single
base-fee deduction for a native coin. The network cost, fixed when the return
is signed, and the final payout are unknown at quote time. Do not show a return amount
while the return is `RETURN_PENDING` or `RETURN_HELD`. For a credited
`LATE_DEPOSIT` deposit, read its `RETURN` withdrawal instead.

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

None: the API's behavior is unchanged. Clients that apply the direct return
rule only to `DEPOSIT_ADDRESS_ALREADY_USED` and `DEPOSIT_ADDRESS_RETIRED`
should also apply it to a `LATE_DEPOSIT` deposit that has a `directReturn`.
Clients that showed no deduction for a native-coin direct return can now
describe it with the rule above.
