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

These comment-only documentation corrections clarify Quick Swap withdrawal
units, Devnet resets, deposit recovery, referral fees and code format,
broker permissions, key errors and REST error details. They describe
existing behavior.

## How clients use it

Keep using the same calls. For example, check a referral link without
credentials over ConnectRPC with this request.

```http
POST /swap.quickswap.v1.QuickSwapExplorerService/GetReferralCodeStatus
Content-Type: application/json

{"code":"Shop-42"}
```

This call accepts up to 64 bytes. A valid code has 4 to 16 characters
after trimming surrounding whitespace. Input is case-insensitive. Use
letters a-z, digits 0-9 and single hyphens, starting and ending with a
letter or digit. Only `CODE_STATUS_VALID` means the link can refer a visitor.

## Migration

None. The wire format, validation rules and behavior are unchanged.
