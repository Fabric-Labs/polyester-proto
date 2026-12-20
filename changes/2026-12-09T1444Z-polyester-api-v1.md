---
services:
  - alerts.v1.PriceAlertService
  - auth.v1.AccountActivityService
  - auth.v1.AddressBookService
  - auth.v1.ApiKeyService
  - auth.v1.AuthService
  - auth.v1.ConnectedAppService
  - auth.v1.MFAService
  - auth.v1.PolicyService
  - auth.v1.ProfileService
  - auth.v1.ResolveService
  - auth.v1.SocialVerificationService
  - auth.v1.SubaccountRoleService
  - auth.v1.SubaccountService
  - auth.v1.SubaccountViewService
  - chain.analytics.v1.ChainAnalyticsService
  - chain.deposit.v1.DepositAddressService
  - chain.guard.v1.GuardSignerService
  - chain.lifecycle.v1.LifecycleReadService
  - chain.withdraw.v1.AutoWithdrawService
  - chain.withdraw.v1.WithdrawService
  - chain.zipper.v1.ZipperService
  - changelog.v1.ChangelogService
  - checkpoints.v1.CheckpointService
  - claims.v1.ClaimsService
  - fees.v1.FeeService
  - ledger.read.v1.LedgerReadService
  - ledger.read.v1.StatementExportService
  - marketdata.v1.HeatmapService
  - marketdata.v1.MarketDataService
  - marketoverview.v1.MarketOverviewService
  - notifications.v1.NotificationService
  - orderbook.v1.OrderbookService
  - orders.v1.OrdersReadService
  - orders.v1.OrdersService
  - pnl.v1.ProfitAndLossService
  - ratelimit.v1.RateLimitService
  - rewards.v1.RewardCampaignService
  - strategies.v1.StrategiesService
  - swap.quickswap.v1.QuickSwapBrokerService
  - swap.quickswap.v1.QuickSwapExplorerService
  - swap.quickswap.v1.QuickSwapReferralService
  - swap.quickswap.v1.QuickSwapService
  - swap.v1.SwapService
  - system.v1.SystemService
  - transfer.v1.DustConversionService
  - transfer.v1.InternalTransferService
  - triggers.v1.TriggersService
  - vip.v1.VIPService
kind: changed
breaking: false
wire_compatible: true
---

## What and why

A ConnectRPC JSON request whose body cannot be decoded is still refused with
HTTP 400 and the Connect code `invalid_argument`, and exactly the same bodies
are refused as before. Only the error message changes: it no longer carries the
request's internal message type name, the JSON parser's own wording, a
`line:column` position or any value the request sent. It names the field by its
path in the request schema, as the request spelled it (camelCase or
snake_case), with list indexes, and `<key>` in place of a map key or of a member
of a free-form JSON object, and says what the field takes.

The messages are, after Connect's own `unmarshal message: ` prefix:

- `request body is not valid JSON`, also for an empty body
- `request body must be an object`
- `invalid value for field <field>: must be <expectation>`, for example
  `must be a base-10 uint32 from 0 to 4294967295`,
  `must be a base-10 fixed64 public id`, `must be a string`,
  `must be an array`, `must be one of <enum value names>, or an enum number`
  `must be an RFC 3339 timestamp string` or
  `must be a string of comma-separated lowerCamelCase field paths`
- `invalid key for field <field>: must be <expectation>` and
  `duplicate key in field <field>`, for a map or a free-form JSON object
- `unknown field "<name>"`, with ` in field <field>` when it is nested
- `duplicate field <field>`
- `field <field> cannot be set together with field <field>`, for two
  alternatives of one choice
- `invalid request body`, when no single field can be named

When a body has several problems, the message names the first one in the
body.

## How clients use it

Nothing changes in the calls. For example:

```http
POST /orders.v1.OrdersReadService/GetOrder
Content-Type: application/json

{"orderId":"0x1"}
```

answers HTTP 400 with:

```json
{"code":"invalid_argument","message":"unmarshal message: invalid value for field orderId: must be a base-10 fixed64 public id"}
```

## Migration

None. Act on the HTTP status and the Connect code `invalid_argument`, which do
not change. The message is for display to people and may be reworded: do not
match on its text.
