---
services:
  - chain.withdraw.v1.WithdrawService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A client that lost the answer to `CreateTradingWithdraw` or
`CreateWalletTradingWithdraw` sends the same request again. When
`deadline_ts_sec` had passed by then, or another check had changed, that retry
was refused although the withdrawal was accepted. Send the same request again
with the same idempotency key, never with a new one, until it has an answer.

The same signed request with the same idempotency key now returns the
withdrawal it started, whatever would refuse a new one today: an expired
`deadline_ts_sec`, a destination that left the whitelist, a changed minimum, a
missing step-up or a wallet removed from the account since. Batch withdrawals
already did this. No field or code is added.

## How clients use it

Requests are unchanged. Repeat the first request byte for byte:

```http
POST /chain.withdraw.v1.WithdrawService/CreateTradingWithdraw
{"payload": {"action": "TO_FUNDING", "assetId": 1, "amountE18": {"lo": "1000000000000000000"}, "deadlineTsSec": "1798000000", "nonce": {"lo": "1"}, "idempotencyKey": "withdraw-1"}, "payloadSignature": "<base64 signature>"}
```

| Answer to the retry | Meaning | What to do |
| --- | --- | --- |
| `intentId` | The withdrawal was accepted. It may have failed since | Read its outcome from its lifecycle flow |
| `ERROR_CODE_CONFLICT` (`aborted`) or `ERROR_CODE_SERVICE_UNAVAILABLE` (`unavailable`) | Not decided yet | Send the same request again |
| `ERROR_CODE_FAILED_PRECONDITION`, "withdrawal was not accepted; submit a new request" | It was not accepted, and any reserved funds were given back | A new withdrawal with a new key is safe |
| `ERROR_CODE_FAILED_PRECONDITION`, "withdraw intent requires manual intervention" | The withdrawal exists and its funds may have moved. Polyester has to resolve it | No new withdrawal. Keep the idempotency key, and the `intentId` if you have it, and contact support |
| `ERROR_CODE_FAILED_PRECONDITION` with any other text, such as "chain contract metadata unavailable" | It does not say whether the withdrawal was accepted | No new withdrawal. Send the same request again later |
| `invalid_argument`, "deadline_ts_sec has expired" | The deadline passed at least a minute ago and this key holds no withdrawal | Sign a new withdrawal |

`ERROR_CODE_FAILED_PRECONDITION` has several meanings, and only its text tells
them apart: `message` over ConnectRPC, `detail` over REST. Only the text
"withdrawal was not accepted; submit a new request" makes a new key safe.
Sending the same request again is always safe: it never starts a second
withdrawal. Other codes with the status `failed_precondition`, such as
`ERROR_CODE_INSUFFICIENT_FUNDS`, keep their meaning.

For the first minute after `deadline_ts_sec`, a request whose key holds no
withdrawal answers `ERROR_CODE_SERVICE_UNAVAILABLE`, not "expired": an earlier
attempt may still be saving one. This also applies to a request that is sent
for the first time just after its deadline.

A refused signature, wallet binding or API-key binding does not say whether an
earlier attempt was saved. It keeps its own code after `deadline_ts_sec` and is
never answered "expired".

Do not sign the request again with a new `deadline_ts_sec` under the same key:
that is a different request and answers `ERROR_CODE_IDEMPOTENCY_CONFLICT`.

## Migration

None.
