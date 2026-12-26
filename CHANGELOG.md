# Changelog

Public contract publications to `develop`, newest first. Each entry lists
the change notes it published; read them under `changes/`.

## 2026-12-25 — develop-20261225T230009Z

0.94.16: trigger holds and fire refusal reasons, VIP sub-account limits, account liquidation status, transfer destination account IDs, late request refusals, market data and order book error codes.

- [2026-12-17T2249Z-lending-v1](changes/2026-12-17T2249Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-22T0140Z-orders-v1](changes/2026-12-22T0140Z-orders-v1.md): added `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-12-22T0330Z-orders-v1](changes/2026-12-22T0330Z-orders-v1.md): changed `orders.v1.OrdersService`, `lending.v1.LendingSettingsService`.
- [2026-12-22T0546Z-triggers-v1](changes/2026-12-22T0546Z-triggers-v1.md): added `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-12-22T1000Z-lending-v1](changes/2026-12-22T1000Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-22T1832Z-orders-v1](changes/2026-12-22T1832Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-12-22T1930Z-orders-v1](changes/2026-12-22T1930Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-12-22T2000Z-triggers-v1](changes/2026-12-22T2000Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-22T2005Z-tradews-v1](changes/2026-12-22T2005Z-tradews-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-22T2116Z-orders-v1](changes/2026-12-22T2116Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-22T2140Z-triggers-v1](changes/2026-12-22T2140Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-12-22T2337Z-partner-v1](changes/2026-12-22T2337Z-partner-v1.md): added `partner.v1.PartnerService`.
- [2026-12-23T0003Z-auth-v1](changes/2026-12-23T0003Z-auth-v1.md): changed `auth.v1.AuthService`. **Breaking.**
- [2026-12-23T0025Z-transfer-v1](changes/2026-12-23T0025Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.v1.SwapService`.
- [2026-12-23T0046Z-lending-v1](changes/2026-12-23T0046Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-23T0049Z-chain-withdraw-v1](changes/2026-12-23T0049Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`.
- [2026-12-23T0144Z-chain-withdraw-v1](changes/2026-12-23T0144Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`.
- [2026-12-23T0318Z-lending-v1](changes/2026-12-23T0318Z-lending-v1.md): added `lending.v1.LendingReadService`.
- [2026-12-23T0435Z-lending-v1](changes/2026-12-23T0435Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-23T0517Z-orders-v1](changes/2026-12-23T0517Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-23T0729Z-strategies-v1](changes/2026-12-23T0729Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-23T0747Z-orders-v1](changes/2026-12-23T0747Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-23T0758Z-marketdata-v1](changes/2026-12-23T0758Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`. **Breaking.**
- [2026-12-23T0812Z-marketdata-v1](changes/2026-12-23T0812Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-12-23T0852Z-lending-v1](changes/2026-12-23T0852Z-lending-v1.md): changed `lending.v1.LendingReadService`, `lending.v1.LendingExplorerService`.
- [2026-12-23T1010Z-ai-v1](changes/2026-12-23T1010Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-23T1014Z-lending-v1](changes/2026-12-23T1014Z-lending-v1.md): changed `lending.v1.LendingReadService`, `lending.v1.LendingService`.
- [2026-12-23T1117Z-triggers-v1](changes/2026-12-23T1117Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-23T1153Z-swap-quickswap-v1](changes/2026-12-23T1153Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`. **Breaking.**
- [2026-12-23T1157Z-orderbook-v1](changes/2026-12-23T1157Z-orderbook-v1.md): changed `orderbook.v1.OrderbookService`. **Breaking.**
- [2026-12-23T1207Z-triggers-v1](changes/2026-12-23T1207Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-23T1336Z-swap-quickswap-v1](changes/2026-12-23T1336Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-23T1344Z-marketdata-v1](changes/2026-12-23T1344Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `marketdata.v1.HeatmapService`. **Breaking.**
- [2026-12-23T1414Z-auth-v1](changes/2026-12-23T1414Z-auth-v1.md): changed `auth.v1.SubaccountService`.
- [2026-12-23T1426Z-transfer-v1](changes/2026-12-23T1426Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-12-23T1427Z-strategies-v1](changes/2026-12-23T1427Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-23T1501Z-transfer-v1](changes/2026-12-23T1501Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`. **Breaking.**
- [2026-12-23T1504Z-chain-withdraw-v1](changes/2026-12-23T1504Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-12-23T1509Z-auth-v1](changes/2026-12-23T1509Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`. **Breaking.**
- [2026-12-23T1530Z-swap-quickswap-v1](changes/2026-12-23T1530Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-23T1605Z-ai-v1](changes/2026-12-23T1605Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-23T1630Z-vip-v1](changes/2026-12-23T1630Z-vip-v1.md): added `vip.v1.VIPService`.
- [2026-12-23T1650Z-ledger-read-v1](changes/2026-12-23T1650Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-12-23T1855Z-rewards-v1](changes/2026-12-23T1855Z-rewards-v1.md): changed `rewards.v1.RewardCampaignService`.
- [2026-12-23T1946Z-triggers-v1](changes/2026-12-23T1946Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-23T1947Z-chain-withdraw-v1](changes/2026-12-23T1947Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-12-23T2018Z-chain-withdraw-v1](changes/2026-12-23T2018Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.WithdrawService`. **Breaking.**
- [2026-12-23T2105Z-chain-withdraw-v1](changes/2026-12-23T2105Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`.
- [2026-12-23T2311Z-ledger-read-v1](changes/2026-12-23T2311Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-12-23T2325Z-transfer-v1](changes/2026-12-23T2325Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`.
- [2026-12-24T0207Z-transfer-v1](changes/2026-12-24T0207Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-12-24T0232Z-chain-withdraw-v1](changes/2026-12-24T0232Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-24T0755Z-marketdata-v1](changes/2026-12-24T0755Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`. **Breaking.**
- [2026-12-24T0812Z-auth-v1](changes/2026-12-24T0812Z-auth-v1.md): changed `auth.v1.AccountActivityService`. **Breaking.**
- [2026-12-24T0841Z-auth-v1](changes/2026-12-24T0841Z-auth-v1.md): changed `auth.v1.AccountActivityService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountViewService`. **Breaking.**
- [2026-12-24T0911Z-transfer-v1](changes/2026-12-24T0911Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-12-24T0922Z-transfer-v1](changes/2026-12-24T0922Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`.
- [2026-12-25T1150Z-swap-quickswap-v1](changes/2026-12-25T1150Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-25T1157Z-swap-quickswap-v1](changes/2026-12-25T1157Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-25T1227Z-swap-quickswap-v1](changes/2026-12-25T1227Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-12-25T1413Z-swap-quickswap-v1](changes/2026-12-25T1413Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-25T1709Z-strategies-v1](changes/2026-12-25T1709Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-25T1719Z-ai-v1](changes/2026-12-25T1719Z-ai-v1.md): added `ai.v1.AssistantService`.

## 2026-12-23 — develop-20261223T090425Z

0.94.15: lending account health and pool amount decimals, subaccount limit, liquidation and borrow-paused cancel reasons, credit order modify refusal.

- [2026-12-19T1100Z-lending-v1](changes/2026-12-19T1100Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-19T1640Z-orders-v1](changes/2026-12-19T1640Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-20T1333Z-orders-v1](changes/2026-12-20T1333Z-orders-v1.md): added `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-12-22T0222Z-orders-v1](changes/2026-12-22T0222Z-orders-v1.md): added `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-12-22T0750Z-marketdata-v1](changes/2026-12-22T0750Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-12-22T0921Z-marketdata-v1](changes/2026-12-22T0921Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-12-22T1021Z-auth-v1](changes/2026-12-22T1021Z-auth-v1.md): changed `auth.v1.SubaccountService`.
- [2026-12-22T1049Z-lending-v1](changes/2026-12-22T1049Z-lending-v1.md): added `lending.v1.LendingExplorerService`.
- [2026-12-22T1250Z-ai-v1](changes/2026-12-22T1250Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-22T1328Z-marketdata-v1](changes/2026-12-22T1328Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-12-22T1438Z-lending-v1](changes/2026-12-22T1438Z-lending-v1.md): added `lending.v1.LendingExplorerService`.
- [2026-12-22T1506Z-lending-v1](changes/2026-12-22T1506Z-lending-v1.md): changed `lending.v1.LendingReadService`, `lending.v1.LendingService`.
- [2026-12-22T1636Z-marketdata-v1](changes/2026-12-22T1636Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-12-22T1715Z-auth-v1](changes/2026-12-22T1715Z-auth-v1.md): changed `auth.v1.SubaccountService`. **Breaking.**
- [2026-12-22T1833Z-lending-v1](changes/2026-12-22T1833Z-lending-v1.md): changed `lending.v1.LendingService`, `lending.v1.LendingSettingsService`, `rewards.v1.RewardCampaignService`, `strategies.v1.StrategiesService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-22T1952Z-triggers-v1](changes/2026-12-22T1952Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-23T0723Z-strategies-v1](changes/2026-12-23T0723Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.

## 2026-12-22 — develop-20261222T103210Z

0.94.14: REST order dry runs answer only their preview, margin orders for owner, admin and leveraged trader roles, directly returned deposits end their flow, a Telegram approval reason for a trigger changed before sending.

- [2026-12-21T1154Z-orders-v1](changes/2026-12-21T1154Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-21T2220Z-orders-v1](changes/2026-12-21T2220Z-orders-v1.md): changed `orders.v1.OrdersService`, `auth.v1.SubaccountRoleService`.
- [2026-12-21T2305Z-chain-lifecycle-v1](changes/2026-12-21T2305Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-12-22T0645Z-notifications-v1](changes/2026-12-22T0645Z-notifications-v1.md): changed `notifications.v1.NotificationService`.

## 2026-12-21 — develop-20261221T213456Z

call auction trades and market data stream 2.0.0, dry runs on order and trigger modify and cancel, and new order, trigger and bot refusal codes and bot pause reasons.

- [2026-12-14T0418Z-orders-v1](changes/2026-12-14T0418Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-14T2151Z-triggers-v1](changes/2026-12-14T2151Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `auth.v1.PolicyService`.
- [2026-12-16T0310Z-tradews-v1](changes/2026-12-16T0310Z-tradews-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-16T0347Z-marketdata-v1](changes/2026-12-16T0347Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `orders.v1.OrdersReadService`, `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-12-16T0551Z-marketdata-v1](changes/2026-12-16T0551Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-12-19T0411Z-orders-v1](changes/2026-12-19T0411Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-19T0709Z-orders-v1](changes/2026-12-19T0709Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-19T1227Z-orders-v1](changes/2026-12-19T1227Z-orders-v1.md): added `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-19T1330Z-strategies-v1](changes/2026-12-19T1330Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-19T2048Z-privatews-v1](changes/2026-12-19T2048Z-privatews-v1.md): removed `orders.v1.OrdersReadService`. **Breaking.**
- [2026-12-19T2236Z-triggers-v1](changes/2026-12-19T2236Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-12-19T2247Z-marketdata-v1](changes/2026-12-19T2247Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-12-19T2313Z-strategies-v1](changes/2026-12-19T2313Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-19T2318Z-orders-v1](changes/2026-12-19T2318Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-12-19T2321Z-transfer-v1](changes/2026-12-19T2321Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`.
- [2026-12-19T2358Z-strategies-v1](changes/2026-12-19T2358Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-20T0052Z-marketdata-v1](changes/2026-12-20T0052Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-12-20T0413Z-orders-v1](changes/2026-12-20T0413Z-orders-v1.md): added `orders.v1.OrdersService`.
- [2026-12-20T0449Z-triggers-v1](changes/2026-12-20T0449Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersReadService`.
- [2026-12-20T0850Z-auth-v1](changes/2026-12-20T0850Z-auth-v1.md): changed `auth.v1.PolicyService`.
- [2026-12-20T1022Z-orders-v1](changes/2026-12-20T1022Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-20T1112Z-orders-v1](changes/2026-12-20T1112Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-20T1131Z-triggers-v1](changes/2026-12-20T1131Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-20T1417Z-lending-v1](changes/2026-12-20T1417Z-lending-v1.md): added `lending.v1.LendingService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-12-20T1533Z-triggers-v1](changes/2026-12-20T1533Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-20T1556Z-orders-v1](changes/2026-12-20T1556Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `lending.v1.LendingService`.
- [2026-12-20T1622Z-ledger-read-v1](changes/2026-12-20T1622Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-12-20T1706Z-orders-v1](changes/2026-12-20T1706Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-20T1729Z-strategies-v1](changes/2026-12-20T1729Z-strategies-v1.md): changed `strategies.v1.StrategiesService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-12-20T2100Z-orders-v1](changes/2026-12-20T2100Z-orders-v1.md): added `orders.v1.OrdersService`.
- [2026-12-20T2214Z-orders-v1](changes/2026-12-20T2214Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-20T2225Z-strategies-v1](changes/2026-12-20T2225Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-20T2254Z-strategies-v1](changes/2026-12-20T2254Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-20T2355Z-strategies-v1](changes/2026-12-20T2355Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-21T0800Z-orders-v1](changes/2026-12-21T0800Z-orders-v1.md): added `orders.v1.OrdersService`.
- [2026-12-21T0828Z-orders-v1](changes/2026-12-21T0828Z-orders-v1.md): added `orders.v1.OrdersService`, `triggers.v1.TriggersService`.

## 2026-12-19 — develop-20261219T174735Z

typed strategy records, full-window backtest results, TWAP jitter, market overview row versions, zipped-asset supply groups and borrow permissions.

- [2026-12-18T0531Z-strategies-v1](changes/2026-12-18T0531Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-18T1107Z-strategies-v1](changes/2026-12-18T1107Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-18T1114Z-orders-v1](changes/2026-12-18T1114Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-18T1332Z-strategies-v1](changes/2026-12-18T1332Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-18T1819Z-triggers-v1](changes/2026-12-18T1819Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-18T2309Z-notifications-v1](changes/2026-12-18T2309Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-18T2312Z-triggers-v1](changes/2026-12-18T2312Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-18T2321Z-marketoverview-v1](changes/2026-12-18T2321Z-marketoverview-v1.md): added `marketoverview.v1.MarketOverviewService`.
- [2026-12-19T0157Z-orders-v1](changes/2026-12-19T0157Z-orders-v1.md): added `orders.v1.OrdersService`, `strategies.v1.StrategiesService`.
- [2026-12-19T0247Z-auth-v1](changes/2026-12-19T0247Z-auth-v1.md): added `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-12-19T0317Z-auth-v1](changes/2026-12-19T0317Z-auth-v1.md): changed `auth.v1.PolicyService`. **Breaking.**
- [2026-12-19T0327Z-chain-zipper-v1](changes/2026-12-19T0327Z-chain-zipper-v1.md): added `chain.zipper.v1.ZipperService`, `chain.analytics.v1.ChainAnalyticsService`.
- [2026-12-19T0336Z-orders-v1](changes/2026-12-19T0336Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-19T0352Z-auth-v1](changes/2026-12-19T0352Z-auth-v1.md): changed `auth.v1.SubaccountService`.
- [2026-12-19T0512Z-orders-v1](changes/2026-12-19T0512Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-19T0534Z-swap-quickswap-v1](changes/2026-12-19T0534Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-19T0747Z-orders-v1](changes/2026-12-19T0747Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-19T0931Z-auth-v1](changes/2026-12-19T0931Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.ApiKeyService`.
- [2026-12-19T1058Z-transfer-v1](changes/2026-12-19T1058Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`.
- [2026-12-19T1251Z-transfer-v1](changes/2026-12-19T1251Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`.

## 2026-12-18 — develop-20261218T131919Z

OTOCO order lists, bot decision history, per-fill fees on trade events and swap price-band reasons.

- [2026-12-16T0436Z-swap-quickswap-v1](changes/2026-12-16T0436Z-swap-quickswap-v1.md): removed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-12-17T0847Z-strategies-v1](changes/2026-12-17T0847Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-17T1019Z-orders-v1](changes/2026-12-17T1019Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-17T1053Z-strategies-v1](changes/2026-12-17T1053Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-17T1300Z-strategies-v1](changes/2026-12-17T1300Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-17T1308Z-triggers-v1](changes/2026-12-17T1308Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-17T1317Z-swap-v1](changes/2026-12-17T1317Z-swap-v1.md): added `swap.v1.SwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-17T2052Z-ai-v1](changes/2026-12-17T2052Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-17T2058Z-orders-v1](changes/2026-12-17T2058Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-17T2059Z-swap-v1](changes/2026-12-17T2059Z-swap-v1.md): changed `swap.v1.SwapService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `chain.withdraw.v1.AutoWithdrawService`, `ai.v1.AssistantService`. **Breaking.**
- [2026-12-17T2222Z-orders-v1](changes/2026-12-17T2222Z-orders-v1.md): changed `orders.v1.OrdersReadService`. **Breaking.**
- [2026-12-17T2240Z-chain-withdraw-v1](changes/2026-12-17T2240Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-17T2247Z-orders-v1](changes/2026-12-17T2247Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-18T0126Z-lending-v1](changes/2026-12-18T0126Z-lending-v1.md): changed `lending.v1.LendingReadService`. **Breaking.**
- [2026-12-18T0644Z-strategies-v1](changes/2026-12-18T0644Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.

## 2026-12-17 — develop-20261217T122444Z

add linked orders, custom ladders, lending account snapshots and session controls.

- [2026-12-15T0419Z-orders-v1](changes/2026-12-15T0419Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-16T0258Z-triggers-v1](changes/2026-12-16T0258Z-triggers-v1.md): removed `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-16T0320Z-orders-v1](changes/2026-12-16T0320Z-orders-v1.md): added `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-16T0419Z-lending-v1](changes/2026-12-16T0419Z-lending-v1.md): removed `lending.v1.LendingReadService`, `lending.v1.LendingExplorerService`. **Breaking.**
- [2026-12-16T0840Z-lending-v1](changes/2026-12-16T0840Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-16T1236Z-ledger-read-v1](changes/2026-12-16T1236Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`, `auth.v1.PolicyService`.
- [2026-12-16T2051Z-orders-v1](changes/2026-12-16T2051Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-12-16T2121Z-ledger-read-v1](changes/2026-12-16T2121Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-12-17T0105Z-auth-v1](changes/2026-12-17T0105Z-auth-v1.md): added `auth.v1.AuthService`, `auth.v1.AccountActivityService`.
- [2026-12-17T0224Z-lending-v1](changes/2026-12-17T0224Z-lending-v1.md): changed `lending.v1.LendingService`, `lending.v1.LendingReadService`. **Breaking.**
- [2026-12-17T0421Z-orders-v1](changes/2026-12-17T0421Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-12-17T0529Z-strategies-v1](changes/2026-12-17T0529Z-strategies-v1.md): changed `strategies.v1.StrategiesService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-12-17T0531Z-notifications-v1](changes/2026-12-17T0531Z-notifications-v1.md): added `notifications.v1.NotificationService`.

## 2026-12-16 — develop-20261216T124109Z

Devnet 0.94.9.

- [2026-12-15T0709Z-orders-v1](changes/2026-12-15T0709Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-15T1333Z-swap-quickswap-v1](changes/2026-12-15T1333Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-15T1414Z-ledger-read-v1](changes/2026-12-15T1414Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-12-15T1741Z-orders-v1](changes/2026-12-15T1741Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-15T2311Z-vip-v1](changes/2026-12-15T2311Z-vip-v1.md): changed `vip.v1.VIPService`.
- [2026-12-16T0115Z-swap-quickswap-v1](changes/2026-12-16T0115Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-16T0153Z-ai-v1](changes/2026-12-16T0153Z-ai-v1.md): changed `ai.v1.AssistantService`. **Breaking.**
- [2026-12-16T0202Z-strategies-v1](changes/2026-12-16T0202Z-strategies-v1.md): added `strategies.v1.StrategiesService`, `notifications.v1.NotificationService`.
- [2026-12-16T0211Z-swap-quickswap-v1](changes/2026-12-16T0211Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-16T0216Z-swap-quickswap-v1](changes/2026-12-16T0216Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-16T0217Z-swap-quickswap-v1](changes/2026-12-16T0217Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-16T0221Z-swap-quickswap-v1](changes/2026-12-16T0221Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-16T0252Z-ledger-read-v1](changes/2026-12-16T0252Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-12-16T0339Z-marketdata-v1](changes/2026-12-16T0339Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`. **Breaking.**
- [2026-12-16T0344Z-ai-v1](changes/2026-12-16T0344Z-ai-v1.md): changed `ai.v1.AssistantService`, `alerts.v1.PriceAlertService`, `notifications.v1.NotificationService`.
- [2026-12-16T0358Z-strategies-v1](changes/2026-12-16T0358Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-16T0406Z-auth-v1](changes/2026-12-16T0406Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`, `lending.v1.LendingReadService`, `lending.v1.LendingSettingsService`. **Breaking.**
- [2026-12-16T0436Z-auth-v1](changes/2026-12-16T0436Z-auth-v1.md): changed `auth.v1.ConnectedAppService`.
- [2026-12-16T0437Z-swap-quickswap-v1](changes/2026-12-16T0437Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.

## 2026-12-15 — develop-20261215T101959Z

0.94.8: trade WebSocket schema 53 with modify outcome and attached trigger IDs on order acks, SDK version check, XLSX and landscape PDF statement exports, lender APR on lending rate points, TWAP slice depth refusal.

- [2026-12-13T0902Z-lending-v1](changes/2026-12-13T0902Z-lending-v1.md): added `lending.v1.LendingService`.
- [2026-12-13T2254Z-triggers-v1](changes/2026-12-13T2254Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-14T1241Z-orders-v1](changes/2026-12-14T1241Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-12-14T1242Z-strategies-v1](changes/2026-12-14T1242Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-14T1630Z-chain-lifecycle-v1](changes/2026-12-14T1630Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-12-14T1712Z-lending-v1](changes/2026-12-14T1712Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-14T1916Z-swap-v1](changes/2026-12-14T1916Z-swap-v1.md): changed `swap.v1.SwapService`. **Breaking.**
- [2026-12-14T2006Z-orders-v1](changes/2026-12-14T2006Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-14T2111Z-orders-v1](changes/2026-12-14T2111Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-14T2155Z-triggers-v1](changes/2026-12-14T2155Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-14T2306Z-system-v1](changes/2026-12-14T2306Z-system-v1.md): added `system.v1.SystemService`.
- [2026-12-15T0317Z-ledger-read-v1](changes/2026-12-15T0317Z-ledger-read-v1.md): added `ledger.read.v1.StatementExportService`.

## 2026-12-14 — develop-20261214T115028Z

expand bot diagnostics, auto-withdraw history, and transfer history.

- [2026-12-11T0326Z-vip-v1](changes/2026-12-11T0326Z-vip-v1.md): changed `vip.v1.VIPService`. **Breaking.**
- [2026-12-11T0755Z-orders-v1](changes/2026-12-11T0755Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-11T1043Z-lending-v1](changes/2026-12-11T1043Z-lending-v1.md): changed `lending.v1.LendingService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountViewService`.
- [2026-12-11T1044Z-swap-quickswap-v1](changes/2026-12-11T1044Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.v1.SwapService`. **Breaking.**
- [2026-12-11T1054Z-ledger-read-v1](changes/2026-12-11T1054Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.
- [2026-12-11T1121Z-triggers-v1](changes/2026-12-11T1121Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-11T1158Z-tradews-v1](changes/2026-12-11T1158Z-tradews-v1.md): changed `lending.v1.LendingService`.
- [2026-12-11T1231Z-lending-v1](changes/2026-12-11T1231Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-11T1251Z-chain-withdraw-v1](changes/2026-12-11T1251Z-chain-withdraw-v1.md): added `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-11T1305Z-chain-withdraw-v1](changes/2026-12-11T1305Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-11T1311Z-auth-v1](changes/2026-12-11T1311Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-12-11T1311Z-orders-v1](changes/2026-12-11T1311Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-11T1314Z-chain-withdraw-v1](changes/2026-12-11T1314Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-12-11T1349Z-triggers-v1](changes/2026-12-11T1349Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-11T1410Z-claims-v1](changes/2026-12-11T1410Z-claims-v1.md): changed `claims.v1.ClaimsService`. **Breaking.**
- [2026-12-11T1415Z-transfer-v1](changes/2026-12-11T1415Z-transfer-v1.md): changed `transfer.v1.DustConversionService`. **Breaking.**
- [2026-12-11T1416Z-transfer-v1](changes/2026-12-11T1416Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-12-11T1428Z-swap-quickswap-v1](changes/2026-12-11T1428Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-11T1448Z-auth-v1](changes/2026-12-11T1448Z-auth-v1.md): changed `auth.v1.ProfileService`. **Breaking.**
- [2026-12-11T1452Z-lending-v1](changes/2026-12-11T1452Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-11T1747Z-swap-quickswap-v1](changes/2026-12-11T1747Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-11T1910Z-alerts-v1](changes/2026-12-11T1910Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`.
- [2026-12-11T1944Z-orders-v1](changes/2026-12-11T1944Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-11T2106Z-chain-withdraw-v1](changes/2026-12-11T2106Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-12-11T2116Z-lending-v1](changes/2026-12-11T2116Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-11T2130Z-lending-v1](changes/2026-12-11T2130Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-12T0312Z-orders-v1](changes/2026-12-12T0312Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-12T0404Z-marketdata-v1](changes/2026-12-12T0404Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `auth.v1.SubaccountService`.
- [2026-12-12T0414Z-orders-v1](changes/2026-12-12T0414Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-12T0421Z-orders-v1](changes/2026-12-12T0421Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-12-12T0445Z-orders-v1](changes/2026-12-12T0445Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-12T0637Z-lending-v1](changes/2026-12-12T0637Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-12T0943Z-chain-withdraw-v1](changes/2026-12-12T0943Z-chain-withdraw-v1.md): added `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`.
- [2026-12-12T1320Z-orders-v1](changes/2026-12-12T1320Z-orders-v1.md): added `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-12-12T1338Z-notifications-v1](changes/2026-12-12T1338Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-12T1408Z-orders-v1](changes/2026-12-12T1408Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-12T1530Z-swap-quickswap-v1](changes/2026-12-12T1530Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-12T1531Z-orders-v1](changes/2026-12-12T1531Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-12-12T1545Z-chain-withdraw-v1](changes/2026-12-12T1545Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `auth.v1.MFAService`. **Breaking.**
- [2026-12-12T1646Z-chain-withdraw-v1](changes/2026-12-12T1646Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `transfer.v1.InternalTransferService`, `chain.guard.v1.GuardSignerService`.
- [2026-12-12T1701Z-swap-quickswap-v1](changes/2026-12-12T1701Z-swap-quickswap-v1.md): removed `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-12-12T1735Z-lending-v1](changes/2026-12-12T1735Z-lending-v1.md): changed `lending.v1.LendingSettingsService`.
- [2026-12-12T1809Z-swap-quickswap-v1](changes/2026-12-12T1809Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-12T1816Z-lending-v1](changes/2026-12-12T1816Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-12T1859Z-lending-v1](changes/2026-12-12T1859Z-lending-v1.md): removed `lending.v1.LendingExplorerService`. **Breaking.**
- [2026-12-12T1902Z-lending-v1](changes/2026-12-12T1902Z-lending-v1.md): changed `lending.v1.LendingSettingsService`, `lending.v1.LendingService`, `lending.v1.LendingReadService`. **Breaking.**
- [2026-12-12T2107Z-lending-v1](changes/2026-12-12T2107Z-lending-v1.md): added `lending.v1.LendingReadService`.
- [2026-12-12T2326Z-orders-v1](changes/2026-12-12T2326Z-orders-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-13T0024Z-triggers-v1](changes/2026-12-13T0024Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-12-13T0116Z-lending-v1](changes/2026-12-13T0116Z-lending-v1.md): changed `lending.v1.LendingReadService`.
- [2026-12-13T0207Z-lending-v1](changes/2026-12-13T0207Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-13T0447Z-lending-v1](changes/2026-12-13T0447Z-lending-v1.md): changed `lending.v1.LendingSettingsService`.
- [2026-12-13T0452Z-lending-v1](changes/2026-12-13T0452Z-lending-v1.md): changed `lending.v1.LendingService`.
- [2026-12-13T0548Z-lending-v1](changes/2026-12-13T0548Z-lending-v1.md): changed `lending.v1.LendingSettingsService`.
- [2026-12-13T1636Z-strategies-v1](changes/2026-12-13T1636Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-13T2056Z-chain-withdraw-v1](changes/2026-12-13T2056Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-12-13T2156Z-orders-v1](changes/2026-12-13T2156Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-14T0408Z-chain-zipper-v1](changes/2026-12-14T0408Z-chain-zipper-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-12-14T0458Z-strategies-v1](changes/2026-12-14T0458Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-14T0528Z-ledger-read-v1](changes/2026-12-14T0528Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-12-14T0621Z-strategies-v1](changes/2026-12-14T0621Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-14T0627Z-strategies-v1](changes/2026-12-14T0627Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-14T0817Z-notifications-v1](changes/2026-12-14T0817Z-notifications-v1.md): added `notifications.v1.NotificationService`.

## 2026-12-11 — develop-20261211T104112Z

0.94.6: Orders trailing-limit buy-only, request deadline and timing refusals, OCO leg child limit, lending permissions, Quick Swap destination minimum.

- [2026-12-07T0703Z-orders-v1](changes/2026-12-07T0703Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `system.v1.SystemService`. **Breaking.**
- [2026-12-10T2333Z-orders-v1](changes/2026-12-10T2333Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**

## 2026-12-11 — develop-20261211T050006Z

orders/triggers: TRAILING_LIMIT_PRICE_BUY_ONLY (329) for a maximum price on a selling trailing stop; lending permissions and per-method errors; withdrawals: remove WITHDRAWALS_PAUSED (52).

- [2026-12-09T0503Z-orders-v1](changes/2026-12-09T0503Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-10T0244Z-lending-v1](changes/2026-12-10T0244Z-lending-v1.md): added `lending.v1.LendingReadService`, `lending.v1.LendingSettingsService`, `lending.v1.LendingExplorerService`, `auth.v1.PolicyService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountViewService`.
- [2026-12-10T2158Z-chain-withdraw-v1](changes/2026-12-10T2158Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**

## 2026-12-10 — develop-20261210T204424Z

Auto-withdraw rules with sweep and keep-at-least sizing, Quick Swap destination minimum reason, OCO leg order limit, strategies share-sized refusal codes, trigger and notification updates.

- [2026-12-09T1312Z-notifications-v1](changes/2026-12-09T1312Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-09T1451Z-auth-v1](changes/2026-12-09T1451Z-auth-v1.md): changed `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-10T0100Z-chain-withdraw-v1](changes/2026-12-10T0100Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`, `auth.v1.SubaccountViewService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-12-10T0410Z-chain-withdraw-v1](changes/2026-12-10T0410Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-10T0953Z-chain-withdraw-v1](changes/2026-12-10T0953Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-12-10T1018Z-chain-withdraw-v1](changes/2026-12-10T1018Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `notifications.v1.NotificationService`.
- [2026-12-10T1243Z-triggers-v1](changes/2026-12-10T1243Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-10T1345Z-strategies-v1](changes/2026-12-10T1345Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-10T1416Z-chain-withdraw-v1](changes/2026-12-10T1416Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-12-10T1422Z-swap-quickswap-v1](changes/2026-12-10T1422Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**

## 2026-12-10 — develop-20261210T112901Z

Add integrator registration, fee profiles and approvals, lending, and earliest statement-history lookup, and remove deployed_again from bot logs.

- [2026-12-06T2146Z-ai-v1](changes/2026-12-06T2146Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-06T2158Z-chain-withdraw-v1](changes/2026-12-06T2158Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-06T2212Z-orders-v1](changes/2026-12-06T2212Z-orders-v1.md): added `triggers.v1.TriggersService`.
- [2026-12-07T0013Z-orders-v1](changes/2026-12-07T0013Z-orders-v1.md): changed `orders.v1.OrdersReadService`. **Breaking.**
- [2026-12-07T1112Z-swap-quickswap-v1](changes/2026-12-07T1112Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-07T1619Z-integrators-v1](changes/2026-12-07T1619Z-integrators-v1.md): added `integrators.v1.IntegratorRegistrationService`, `integrators.v1.IntegratorApprovalService`.
- [2026-12-07T1621Z-strategies-v1](changes/2026-12-07T1621Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-07T1629Z-auth-v1](changes/2026-12-07T1629Z-auth-v1.md): added `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-07T1732Z-strategies-v1](changes/2026-12-07T1732Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-07T1805Z-strategies-v1](changes/2026-12-07T1805Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-07T2148Z-chain-withdraw-v1](changes/2026-12-07T2148Z-chain-withdraw-v1.md): added `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-07T2204Z-swap-v1](changes/2026-12-07T2204Z-swap-v1.md): changed `swap.v1.SwapService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-12-07T2205Z-triggers-v1](changes/2026-12-07T2205Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersReadService`.
- [2026-12-07T2211Z-notifications-v1](changes/2026-12-07T2211Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-07T2234Z-swap-v1](changes/2026-12-07T2234Z-swap-v1.md): changed `swap.v1.SwapService`, `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-12-08T0230Z-notifications-v1](changes/2026-12-08T0230Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-08T0334Z-orders-v1](changes/2026-12-08T0334Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-12-08T0404Z-notifications-v1](changes/2026-12-08T0404Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-08T0433Z-swap-quickswap-v1](changes/2026-12-08T0433Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-08T0755Z-strategies-v1](changes/2026-12-08T0755Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-08T1251Z-strategies-v1](changes/2026-12-08T1251Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-08T1306Z-strategies-v1](changes/2026-12-08T1306Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1329Z-notifications-v1](changes/2026-12-08T1329Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-08T1509Z-notifications-v1](changes/2026-12-08T1509Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-08T1537Z-transfer-v1](changes/2026-12-08T1537Z-transfer-v1.md): added `transfer.v1.InternalTransferService`.
- [2026-12-08T1541Z-orders-v1](changes/2026-12-08T1541Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-08T1543Z-swap-quickswap-v1](changes/2026-12-08T1543Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-08T1553Z-strategies-v1](changes/2026-12-08T1553Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1556Z-strategies-v1](changes/2026-12-08T1556Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1558Z-swap-quickswap-v1](changes/2026-12-08T1558Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`.
- [2026-12-08T1603Z-system-v1](changes/2026-12-08T1603Z-system-v1.md): changed `system.v1.SystemService`.
- [2026-12-08T1614Z-strategies-v1](changes/2026-12-08T1614Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1750Z-swap-v1](changes/2026-12-08T1750Z-swap-v1.md): added `swap.v1.SwapService`.
- [2026-12-08T1804Z-swap-quickswap-v1](changes/2026-12-08T1804Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-08T1839Z-strategies-v1](changes/2026-12-08T1839Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1847Z-strategies-v1](changes/2026-12-08T1847Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-08T1930Z-swap-v1](changes/2026-12-08T1930Z-swap-v1.md): added `swap.v1.SwapService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-12-08T2140Z-auth-v1](changes/2026-12-08T2140Z-auth-v1.md): added `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`.
- [2026-12-08T2141Z-auth-v1](changes/2026-12-08T2141Z-auth-v1.md): added `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`, `swap.quickswap.v1.QuickSwapBrokerService`, `notifications.v1.NotificationService`.
- [2026-12-08T2249Z-strategies-v1](changes/2026-12-08T2249Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-09T0135Z-strategies-v1](changes/2026-12-09T0135Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-09T0424Z-orders-v1](changes/2026-12-09T0424Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-09T0505Z-strategies-v1](changes/2026-12-09T0505Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-09T0856Z-swap-v1](changes/2026-12-09T0856Z-swap-v1.md): changed `swap.v1.SwapService`.
- [2026-12-09T0902Z-swap-v1](changes/2026-12-09T0902Z-swap-v1.md): changed `swap.v1.SwapService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-09T0903Z-ledger-read-v1](changes/2026-12-09T0903Z-ledger-read-v1.md): added `ledger.read.v1.StatementExportService`.
- [2026-12-09T0926Z-orders-v1](changes/2026-12-09T0926Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-12-09T0951Z-strategies-v1](changes/2026-12-09T0951Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-09T1117Z-orders-v1](changes/2026-12-09T1117Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `ledger.read.v1.LedgerReadService`, `chain.lifecycle.v1.LifecycleReadService`. **Breaking.**
- [2026-12-09T1138Z-chain-lifecycle-v1](changes/2026-12-09T1138Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-12-09T1318Z-ledger-read-v1](changes/2026-12-09T1318Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.
- [2026-12-09T1318Z-marketdata-v1](changes/2026-12-09T1318Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-12-09T1318Z-transfer-v1](changes/2026-12-09T1318Z-transfer-v1.md): changed `transfer.v1.DustConversionService`.
- [2026-12-09T1444Z-polyester-api-v1](changes/2026-12-09T1444Z-polyester-api-v1.md): changed `alerts.v1.PriceAlertService`, `auth.v1.AccountActivityService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.ConnectedAppService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `chain.zipper.v1.ZipperService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `marketdata.v1.HeatmapService`, `marketdata.v1.MarketDataService`, `marketoverview.v1.MarketOverviewService`, `notifications.v1.NotificationService`, `orderbook.v1.OrderbookService`, `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `pnl.v1.ProfitAndLossService`, `ratelimit.v1.RateLimitService`, `rewards.v1.RewardCampaignService`, `strategies.v1.StrategiesService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`, `swap.v1.SwapService`, `system.v1.SystemService`, `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`, `vip.v1.VIPService`.
- [2026-12-09T1518Z-orders-v1](changes/2026-12-09T1518Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `auth.v1.PolicyService`. **Breaking.**
- [2026-12-09T1711Z-strategies-v1](changes/2026-12-09T1711Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-09T1755Z-orders-v1](changes/2026-12-09T1755Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-10T0056Z-lending-v1](changes/2026-12-10T0056Z-lending-v1.md): added `lending.v1.LendingReadService`, `lending.v1.LendingSettingsService`, `lending.v1.LendingExplorerService`.
- [2026-12-10T0224Z-ai-v1](changes/2026-12-10T0224Z-ai-v1.md): changed `ai.v1.AssistantService`. **Breaking.**
- [2026-12-10T0234Z-strategies-v1](changes/2026-12-10T0234Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-10T0327Z-notifications-v1](changes/2026-12-10T0327Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-10T0639Z-alerts-v1](changes/2026-12-10T0639Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`.

## 2026-12-07 — develop-20261207T184725Z

devnet 0.94.3: Swap-linked order origins, multi-kind and multi-state flow filters with Zipper request IDs, selectable dust conversion with refusal reasons and PnL as a sale, bot funding top-ups, tested badges and explanation films, assistant page reading, quick replies, POV, swap-over-time and attached-exit previews, auto-withdraw and security activity notifications, and QuickSwap affiliate vault and broker activity updates.

- [2026-12-04T1229Z-notifications-v1](changes/2026-12-04T1229Z-notifications-v1.md): added `notifications.v1.NotificationService`.
- [2026-12-04T1447Z-chain-lifecycle-v1](changes/2026-12-04T1447Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`. **Breaking.**
- [2026-12-04T1448Z-chain-lifecycle-v1](changes/2026-12-04T1448Z-chain-lifecycle-v1.md): added `chain.lifecycle.v1.LifecycleReadService`.
- [2026-12-04T1451Z-transfer-v1](changes/2026-12-04T1451Z-transfer-v1.md): changed `transfer.v1.DustConversionService`.
- [2026-12-04T1529Z-orders-v1](changes/2026-12-04T1529Z-orders-v1.md): added `orders.v1.OrdersReadService`.
- [2026-12-04T1551Z-transfer-v1](changes/2026-12-04T1551Z-transfer-v1.md): changed `transfer.v1.DustConversionService`.
- [2026-12-04T1740Z-ai-v1](changes/2026-12-04T1740Z-ai-v1.md): changed `ai.v1.AssistantService`. **Breaking.**
- [2026-12-04T2144Z-pnl-v1](changes/2026-12-04T2144Z-pnl-v1.md): added `pnl.v1.ProfitAndLossService`.
- [2026-12-04T2200Z-transfer-v1](changes/2026-12-04T2200Z-transfer-v1.md): added `transfer.v1.DustConversionService`.
- [2026-12-04T2246Z-transfer-v1](changes/2026-12-04T2246Z-transfer-v1.md): added `transfer.v1.DustConversionService`.
- [2026-12-05T0240Z-strategies-v1](changes/2026-12-05T0240Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-05T0729Z-chain-analytics-v1](changes/2026-12-05T0729Z-chain-analytics-v1.md): changed `chain.analytics.v1.ChainAnalyticsService`.
- [2026-12-05T1306Z-strategies-v1](changes/2026-12-05T1306Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-05T1416Z-strategies-v1](changes/2026-12-05T1416Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-05T1837Z-strategies-v1](changes/2026-12-05T1837Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-12-06T0021Z-strategies-v1](changes/2026-12-06T0021Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-06T0657Z-strategies-v1](changes/2026-12-06T0657Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-06T1024Z-strategies-v1](changes/2026-12-06T1024Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-06T1201Z-strategies-v1](changes/2026-12-06T1201Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-06T1304Z-swap-quickswap-v1](changes/2026-12-06T1304Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-12-06T1304Z-triggers-v1](changes/2026-12-06T1304Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-06T1308Z-pnl-v1](changes/2026-12-06T1308Z-pnl-v1.md): changed `pnl.v1.ProfitAndLossService`.
- [2026-12-06T1325Z-ai-v1](changes/2026-12-06T1325Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-06T1349Z-pnl-v1](changes/2026-12-06T1349Z-pnl-v1.md): changed `pnl.v1.ProfitAndLossService`.
- [2026-12-06T1627Z-strategies-v1](changes/2026-12-06T1627Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-06T1759Z-ai-v1](changes/2026-12-06T1759Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-06T1823Z-ai-v1](changes/2026-12-06T1823Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-06T2000Z-ai-v1](changes/2026-12-06T2000Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-06T2039Z-notifications-v1](changes/2026-12-06T2039Z-notifications-v1.md): added `notifications.v1.NotificationService`.
- [2026-12-06T2102Z-ai-v1](changes/2026-12-06T2102Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-06T2111Z-ai-v1](changes/2026-12-06T2111Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-06T2127Z-ai-v1](changes/2026-12-06T2127Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-12-06T2134Z-ai-v1](changes/2026-12-06T2134Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-06T2202Z-pnl-v1](changes/2026-12-06T2202Z-pnl-v1.md): changed `pnl.v1.ProfitAndLossService`.
- [2026-12-07T0056Z-marketdata-v1](changes/2026-12-07T0056Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-12-07T0132Z-swap-quickswap-v1](changes/2026-12-07T0132Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-07T0146Z-privatews-v1](changes/2026-12-07T0146Z-privatews-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-12-07T0257Z-swap-quickswap-v1](changes/2026-12-07T0257Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-07T0335Z-ai-v1](changes/2026-12-07T0335Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-12-07T0452Z-auth-v1](changes/2026-12-07T0452Z-auth-v1.md): added `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`.
- [2026-12-07T0931Z-swap-quickswap-v1](changes/2026-12-07T0931Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-07T1039Z-swap-quickswap-v1](changes/2026-12-07T1039Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-12-07T1236Z-notifications-v1](changes/2026-12-07T1236Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-12-07T1410Z-swap-quickswap-v1](changes/2026-12-07T1410Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.

## 2026-12-04 — develop-20261204T145036Z

devnet 0.94.2: StaticPeg offset_increments, resource-kind references in REST, lending transfer codes, completed-sell PnL statistics, 100-amount Trading-to-Funding batches, an orders:trade scope for connected apps, Swap cancel approvals, QuickSwap address checks and partner applications, and Strategies bot resume, funding, backtest and fund-return updates.

- [2026-11-27T0811Z-strategies-v1](changes/2026-11-27T0811Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-30T0725Z-strategies-v1](changes/2026-11-30T0725Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-30T0803Z-strategies-v1](changes/2026-11-30T0803Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-30T2019Z-strategies-v1](changes/2026-11-30T2019Z-strategies-v1.md): added `strategies.v1.StrategiesService`, `auth.v1.PolicyService`.
- [2026-12-02T1425Z-orders-v1](changes/2026-12-02T1425Z-orders-v1.md): changed `ai.v1.AssistantService`, `alerts.v1.PriceAlertService`, `auth.v1.AccountActivityService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.ConnectedAppService`, `auth.v1.PolicyService`, `auth.v1.ResolveService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `notifications.v1.NotificationService`, `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `pnl.v1.ProfitAndLossService`, `ratelimit.v1.RateLimitService`, `strategies.v1.StrategiesService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`, `swap.v1.SwapService`, `system.v1.SystemService`, `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-02T2334Z-strategies-v1](changes/2026-12-02T2334Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-02T2338Z-strategies-v1](changes/2026-12-02T2338Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-02T2349Z-strategies-v1](changes/2026-12-02T2349Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-03T0009Z-ledger-v1](changes/2026-12-03T0009Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`, `ai.v1.AssistantService`.
- [2026-12-03T0031Z-strategies-v1](changes/2026-12-03T0031Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-03T0049Z-pnl-v1](changes/2026-12-03T0049Z-pnl-v1.md): changed `pnl.v1.ProfitAndLossService`. **Breaking.**
- [2026-12-03T0120Z-strategies-v1](changes/2026-12-03T0120Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-03T0121Z-strategies-v1](changes/2026-12-03T0121Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-03T0229Z-strategies-v1](changes/2026-12-03T0229Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-03T0407Z-strategies-v1](changes/2026-12-03T0407Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-03T0516Z-ledger-v1](changes/2026-12-03T0516Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`, `ai.v1.AssistantService`.
- [2026-12-03T0600Z-strategies-v1](changes/2026-12-03T0600Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-03T0931Z-strategies-v1](changes/2026-12-03T0931Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-03T1147Z-swap-quickswap-v1](changes/2026-12-03T1147Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapReferralService`. **Breaking.**
- [2026-12-03T1200Z-swap-quickswap-v1](changes/2026-12-03T1200Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`. **Breaking.**
- [2026-12-03T1208Z-swap-quickswap-v1](changes/2026-12-03T1208Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-12-03T1645Z-triggers-v1](changes/2026-12-03T1645Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-12-03T1820Z-strategies-v1](changes/2026-12-03T1820Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-03T1828Z-chain-withdraw-v1](changes/2026-12-03T1828Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`.
- [2026-12-03T2025Z-transfer-v1](changes/2026-12-03T2025Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`.
- [2026-12-03T2028Z-triggers-v1](changes/2026-12-03T2028Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-03T2037Z-strategies-v1](changes/2026-12-03T2037Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-12-03T2230Z-orders-v1](changes/2026-12-03T2230Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-12-04T0136Z-auth-v1](changes/2026-12-04T0136Z-auth-v1.md): added `auth.v1.ConnectedAppService`.
- [2026-12-04T0227Z-swap-quickswap-v1](changes/2026-12-04T0227Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-12-04T0854Z-strategies-v1](changes/2026-12-04T0854Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-12-04T1018Z-notifications-v1](changes/2026-12-04T1018Z-notifications-v1.md): added `notifications.v1.NotificationService`.

## 2026-12-03 — develop-20261203T073105Z

devnet 0.94.1: percent-of-volume (POV) orders, a SWAPS channel on the private WebSocket, Swap purpose, opaque names for trigger-placed orders, shared OCO list IDs, Quick Swap bridge quote precision, release post banners, and Sign in with Polyester for MCP apps.

- [2026-11-26T0822Z-triggers-v1](changes/2026-11-26T0822Z-triggers-v1.md): added `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-30T0100Z-privatews-v1](changes/2026-11-30T0100Z-privatews-v1.md): added `swap.v1.SwapService`.
- [2026-11-30T0808Z-orders-v1](changes/2026-11-30T0808Z-orders-v1.md): added `ai.v1.AssistantService`, `alerts.v1.PriceAlertService`, `auth.v1.AccountActivityService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.ConnectedAppService`, `auth.v1.PolicyService`, `auth.v1.ResolveService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `notifications.v1.NotificationService`, `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `pnl.v1.ProfitAndLossService`, `ratelimit.v1.RateLimitService`, `strategies.v1.StrategiesService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`, `swap.v1.SwapService`, `system.v1.SystemService`, `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`.
- [2026-11-30T0924Z-orders-v1](changes/2026-11-30T0924Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-30T1206Z-changelog-v1](changes/2026-11-30T1206Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-30T1357Z-swap-v1](changes/2026-11-30T1357Z-swap-v1.md): changed `swap.v1.SwapService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-30T1738Z-marketdata-v1](changes/2026-11-30T1738Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-12-02T1013Z-triggers-v1](changes/2026-12-02T1013Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-12-02T1023Z-orders-v1](changes/2026-12-02T1023Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-12-02T1149Z-triggers-v1](changes/2026-12-02T1149Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-12-02T1218Z-swap-quickswap-v1](changes/2026-12-02T1218Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-12-02T1219Z-chain-analytics-v1](changes/2026-12-02T1219Z-chain-analytics-v1.md): changed `chain.analytics.v1.ChainAnalyticsService`.
- [2026-12-02T1438Z-marketdata-v1](changes/2026-12-02T1438Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `marketoverview.v1.MarketOverviewService`.
- [2026-12-02T1856Z-swap-quickswap-v1](changes/2026-12-02T1856Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-12-02T2022Z-swap-quickswap-v1](changes/2026-12-02T2022Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`. **Breaking.**
- [2026-12-02T2314Z-auth-v1](changes/2026-12-02T2314Z-auth-v1.md): changed `auth.v1.ConnectedAppService`.

## 2026-11-30 — develop-20261130T130121Z

devnet 0.94.0: GetModifyOrderResult, statement export options (reporting currency, CSV/PDF), order lineage filters, trigger status, resume and retry semantics, Swap versions and ListSwapOrders, internal transfer batch request hashes, strategy bot pause and stop reasons, BatchReplaceOrders accepted_ts from the account engine.

- [2026-11-26T0345Z-ledger-read-v1](changes/2026-11-26T0345Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.
- [2026-11-26T0521Z-ledger-read-v1](changes/2026-11-26T0521Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-26T0630Z-strategies-v1](changes/2026-11-26T0630Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-26T0631Z-auth-v1](changes/2026-11-26T0631Z-auth-v1.md): added `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`.
- [2026-11-26T1424Z-auth-v1](changes/2026-11-26T1424Z-auth-v1.md): changed `auth.v1.ApiKeyService`. **Breaking.**
- [2026-11-26T1529Z-strategies-v1](changes/2026-11-26T1529Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-27T0455Z-orders-v1](changes/2026-11-27T0455Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-11-27T0508Z-orders-v1](changes/2026-11-27T0508Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-27T0729Z-strategies-v1](changes/2026-11-27T0729Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-27T0806Z-orders-v1](changes/2026-11-27T0806Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-27T0824Z-orders-v1](changes/2026-11-27T0824Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-27T1358Z-triggers-v1](changes/2026-11-27T1358Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-27T1434Z-ledger-read-v1](changes/2026-11-27T1434Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.
- [2026-11-27T1531Z-orders-v1](changes/2026-11-27T1531Z-orders-v1.md): added `orders.v1.OrdersReadService`.
- [2026-11-27T1610Z-triggers-v1](changes/2026-11-27T1610Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-27T2058Z-triggers-v1](changes/2026-11-27T2058Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-27T2131Z-strategies-v1](changes/2026-11-27T2131Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-27T2156Z-orders-v1](changes/2026-11-27T2156Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-27T2245Z-orders-v1](changes/2026-11-27T2245Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-28T0206Z-triggers-v1](changes/2026-11-28T0206Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-28T0303Z-orders-v1](changes/2026-11-28T0303Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-28T1618Z-orders-v1](changes/2026-11-28T1618Z-orders-v1.md): added `orders.v1.OrdersReadService`.
- [2026-11-28T1750Z-strategies-v1](changes/2026-11-28T1750Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-28T1928Z-strategies-v1](changes/2026-11-28T1928Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-29T0817Z-orders-v1](changes/2026-11-29T0817Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-11-29T1452Z-swap-v1](changes/2026-11-29T1452Z-swap-v1.md): changed `swap.v1.SwapService`. **Breaking.**
- [2026-11-29T1758Z-transfer-v1](changes/2026-11-29T1758Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`.
- [2026-11-30T0015Z-swap-v1](changes/2026-11-30T0015Z-swap-v1.md): changed `swap.v1.SwapService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-30T0130Z-privatews-v1](changes/2026-11-30T0130Z-privatews-v1.md): changed `auth.v1.AuthService`.
- [2026-11-30T0507Z-orders-v1](changes/2026-11-30T0507Z-orders-v1.md): changed `orders.v1.OrdersReadService`.

## 2026-11-26 — develop-20261126T142600Z

API reference fixes: admin API key operations, internal-transfer batch and order examples.

- [2026-11-26T1205Z-auth-v1](changes/2026-11-26T1205Z-auth-v1.md): changed `auth.v1.ApiKeyService`, `auth.v1.PolicyService`.

## 2026-11-26 — develop-20261126T110905Z

Release 0.93.12: Strategies bot API changes, LEDGER and BALANCES statement exports, Quick Swap payout conversions, auth sub-account changes and AI API updates.

- [2026-11-23T1944Z-strategies-v1](changes/2026-11-23T1944Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-24T0000Z-strategies-v1](changes/2026-11-24T0000Z-strategies-v1.md): added `strategies.v1.StrategiesService`, `auth.v1.PolicyService`.
- [2026-11-24T0130Z-strategies-v1](changes/2026-11-24T0130Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-24T2250Z-strategies-v1](changes/2026-11-24T2250Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-25T0618Z-swap-quickswap-v1](changes/2026-11-25T0618Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-25T0619Z-ai-v1](changes/2026-11-25T0619Z-ai-v1.md): changed `ai.v1.AssistantService`. **Breaking.**
- [2026-11-25T0822Z-ledger-read-v1](changes/2026-11-25T0822Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-11-25T1312Z-strategies-v1](changes/2026-11-25T1312Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-25T1352Z-auth-v1](changes/2026-11-25T1352Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.ApiKeyService`. **Breaking.**
- [2026-11-25T1418Z-auth-v1](changes/2026-11-25T1418Z-auth-v1.md): added `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`.
- [2026-11-25T1628Z-ai-v1](changes/2026-11-25T1628Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-25T1758Z-strategies-v1](changes/2026-11-25T1758Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-25T1859Z-strategies-v1](changes/2026-11-25T1859Z-strategies-v1.md): added `strategies.v1.StrategiesService`, `auth.v1.PolicyService`.
- [2026-11-25T2330Z-ledger-read-v1](changes/2026-11-25T2330Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.

## 2026-11-25 — develop-20261125T131445Z

0.93.11: Swap cancel and listing, order controls, read-model and reference updates.

- [2026-11-23T0028Z-orders-v1](changes/2026-11-23T0028Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-23T0626Z-orders-v1](changes/2026-11-23T0626Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-24T0725Z-transfer-v1](changes/2026-11-24T0725Z-transfer-v1.md): added `transfer.v1.InternalTransferService`.
- [2026-11-24T0811Z-swap-v1](changes/2026-11-24T0811Z-swap-v1.md): added `swap.v1.SwapService`, `auth.v1.SubaccountService`. **Breaking.**
- [2026-11-24T1001Z-swap-v1](changes/2026-11-24T1001Z-swap-v1.md): changed `swap.v1.SwapService`.
- [2026-11-24T1434Z-swap-v1](changes/2026-11-24T1434Z-swap-v1.md): added `swap.v1.SwapService`.
- [2026-11-24T2204Z-swap-v1](changes/2026-11-24T2204Z-swap-v1.md): changed `swap.v1.SwapService`.
- [2026-11-25T0635Z-orders-v1](changes/2026-11-25T0635Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `ai.v1.AssistantService`.

## 2026-11-24 — develop-20261124T155755Z

two-leg and scheduled swaps, strategy community listings, auto-withdraw payout assets and market overview statistics.

- [2026-11-23T1116Z-strategies-v1](changes/2026-11-23T1116Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-23T1124Z-strategies-v1](changes/2026-11-23T1124Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-23T1329Z-swap-quickswap-v1](changes/2026-11-23T1329Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-23T1435Z-ledger-read-v1](changes/2026-11-23T1435Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-11-23T1522Z-chain-withdraw-v1](changes/2026-11-23T1522Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapService`. **Breaking.**
- [2026-11-23T1522Z-strategies-v1](changes/2026-11-23T1522Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-23T1641Z-strategies-v1](changes/2026-11-23T1641Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-23T1658Z-orders-v1](changes/2026-11-23T1658Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-23T1703Z-marketdata-v1](changes/2026-11-23T1703Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-11-23T2103Z-ai-v1](changes/2026-11-23T2103Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-23T2210Z-strategies-v1](changes/2026-11-23T2210Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-23T2234Z-chain-withdraw-v1](changes/2026-11-23T2234Z-chain-withdraw-v1.md): added `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-23T2243Z-swap-v1](changes/2026-11-23T2243Z-swap-v1.md): changed `swap.v1.SwapService`. **Breaking.**
- [2026-11-23T2256Z-ai-v1](changes/2026-11-23T2256Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-23T2348Z-triggers-v1](changes/2026-11-23T2348Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-24T0003Z-marketoverview-v1](changes/2026-11-24T0003Z-marketoverview-v1.md): added `marketoverview.v1.MarketOverviewService`.
- [2026-11-24T0100Z-triggers-v1](changes/2026-11-24T0100Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-24T0125Z-ai-v1](changes/2026-11-24T0125Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-24T0129Z-orders-v1](changes/2026-11-24T0129Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-24T0211Z-marketoverview-v1](changes/2026-11-24T0211Z-marketoverview-v1.md): added `marketoverview.v1.MarketOverviewService`.
- [2026-11-24T0218Z-ledger-read-v1](changes/2026-11-24T0218Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-24T0240Z-orders-v1](changes/2026-11-24T0240Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-24T0252Z-strategies-v1](changes/2026-11-24T0252Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-24T0359Z-fees-v1](changes/2026-11-24T0359Z-fees-v1.md): changed `fees.v1.FeeService`.
- [2026-11-24T0453Z-marketoverview-v1](changes/2026-11-24T0453Z-marketoverview-v1.md): changed `marketoverview.v1.MarketOverviewService`.
- [2026-11-24T0523Z-strategies-v1](changes/2026-11-24T0523Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-24T0620Z-transfer-v1](changes/2026-11-24T0620Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`.

## 2026-11-23 — develop-20261123T082325Z

Index price candles, stricter request validation, strategy money cards and market rules, and retry-safe sub-account creation.

- [2026-11-20T2357Z-strategies-v1](changes/2026-11-20T2357Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-21T0503Z-marketdata-v1](changes/2026-11-21T0503Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`. **Breaking.**
- [2026-11-21T0515Z-swap-quickswap-v1](changes/2026-11-21T0515Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-21T0654Z-strategies-v1](changes/2026-11-21T0654Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-21T0824Z-ledger-read-v1](changes/2026-11-21T0824Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-21T1310Z-strategies-v1](changes/2026-11-21T1310Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-21T1518Z-ai-v1](changes/2026-11-21T1518Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-21T1600Z-strategies-v1](changes/2026-11-21T1600Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-21T1613Z-strategies-v1](changes/2026-11-21T1613Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-21T2325Z-strategies-v1](changes/2026-11-21T2325Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-22T0040Z-strategies-v1](changes/2026-11-22T0040Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-22T0150Z-strategies-v1](changes/2026-11-22T0150Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-22T0220Z-ai-v1](changes/2026-11-22T0220Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-22T0308Z-chain-lifecycle-v1](changes/2026-11-22T0308Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-11-22T0427Z-auth-v1](changes/2026-11-22T0427Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-22T0516Z-auth-v1](changes/2026-11-22T0516Z-auth-v1.md): changed `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`. **Breaking.**
- [2026-11-22T0606Z-changelog-v1](changes/2026-11-22T0606Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-22T0618Z-strategies-v1](changes/2026-11-22T0618Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-22T0928Z-ledger-v1](changes/2026-11-22T0928Z-ledger-v1.md): added `ledger.read.v1.LedgerReadService`.
- [2026-11-22T0941Z-ai-v1](changes/2026-11-22T0941Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-22T1023Z-strategies-v1](changes/2026-11-22T1023Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-22T1143Z-strategies-v1](changes/2026-11-22T1143Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-22T1234Z-auth-v1](changes/2026-11-22T1234Z-auth-v1.md): added `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`.
- [2026-11-22T1523Z-strategies-v1](changes/2026-11-22T1523Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-22T1548Z-marketdata-v1](changes/2026-11-22T1548Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-22T1708Z-strategies-v1](changes/2026-11-22T1708Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.

## 2026-11-21 — develop-20261121T092627Z

Exact Trading balance updates with epoch and sequence positions, profit and loss and trading statistics, cancel-all for triggers, rate-limit and order book heatmap updates, strategy bot access for API keys, and QuickSwap service changes..

- [2026-11-18T2247Z-marketdata-v1](changes/2026-11-18T2247Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-11-19T1047Z-ratelimit-v1](changes/2026-11-19T1047Z-ratelimit-v1.md): changed `ratelimit.v1.RateLimitService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `fees.v1.FeeService`. **Breaking.**
- [2026-11-19T1253Z-strategies-v1](changes/2026-11-19T1253Z-strategies-v1.md): changed `strategies.v1.StrategiesService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-11-19T1504Z-ledger-read-v1](changes/2026-11-19T1504Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-19T1821Z-swap-quickswap-v1](changes/2026-11-19T1821Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-11-19T1828Z-strategies-v1](changes/2026-11-19T1828Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-19T2027Z-orders-v1](changes/2026-11-19T2027Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-19T2028Z-marketoverview-v1](changes/2026-11-19T2028Z-marketoverview-v1.md): added `marketoverview.v1.MarketOverviewService`.
- [2026-11-19T2033Z-marketdata-v1](changes/2026-11-19T2033Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-11-19T2109Z-strategies-v1](changes/2026-11-19T2109Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-19T2144Z-strategies-v1](changes/2026-11-19T2144Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-19T2207Z-auth-v1](changes/2026-11-19T2207Z-auth-v1.md): changed `auth.v1.SubaccountService`, `auth.v1.PolicyService`, `auth.v1.AddressBookService`. **Breaking.**
- [2026-11-20T0018Z-swap-quickswap-v1](changes/2026-11-20T0018Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-20T0029Z-swap-quickswap-v1](changes/2026-11-20T0029Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-20T0422Z-auth-v1](changes/2026-11-20T0422Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-20T0523Z-strategies-v1](changes/2026-11-20T0523Z-strategies-v1.md): added `strategies.v1.StrategiesService`.
- [2026-11-20T0604Z-swap-quickswap-v1](changes/2026-11-20T0604Z-swap-quickswap-v1.md): removed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-11-20T0609Z-auth-v1](changes/2026-11-20T0609Z-auth-v1.md): changed `auth.v1.ConnectedAppService`.
- [2026-11-20T0700Z-triggers-v1](changes/2026-11-20T0700Z-triggers-v1.md): added `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-20T1030Z-pnl-v1](changes/2026-11-20T1030Z-pnl-v1.md): added `pnl.v1.ProfitAndLossService`, `auth.v1.PolicyService`.
- [2026-11-20T1137Z-strategies-v1](changes/2026-11-20T1137Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-20T1424Z-strategies-v1](changes/2026-11-20T1424Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-20T1626Z-strategies-v1](changes/2026-11-20T1626Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-20T1634Z-ai-v1](changes/2026-11-20T1634Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-20T1640Z-strategies-v1](changes/2026-11-20T1640Z-strategies-v1.md): changed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-20T1700Z-auth-v1](changes/2026-11-20T1700Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-20T1805Z-ledger-v1](changes/2026-11-20T1805Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-20T1812Z-strategies-v1](changes/2026-11-20T1812Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-20T1900Z-pnl-v1](changes/2026-11-20T1900Z-pnl-v1.md): changed `pnl.v1.ProfitAndLossService`.
- [2026-11-20T2020Z-ledger-read-v1](changes/2026-11-20T2020Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-20T2126Z-strategies-v1](changes/2026-11-20T2126Z-strategies-v1.md): removed `strategies.v1.StrategiesService`. **Breaking.**
- [2026-11-20T2231Z-strategies-v1](changes/2026-11-20T2231Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.

## 2026-11-20 — develop-20261120T010241Z

Release 0.93.7 public contract.

- [2026-11-18T1036Z-strategies-v1](changes/2026-11-18T1036Z-strategies-v1.md): changed `strategies.v1.StrategiesService`, `auth.v1.PolicyService`.
- [2026-11-18T1039Z-triggers-v1](changes/2026-11-18T1039Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-18T1231Z-ledger-read-v1](changes/2026-11-18T1231Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-18T1255Z-strategies-v1](changes/2026-11-18T1255Z-strategies-v1.md): changed `strategies.v1.StrategiesService`.
- [2026-11-18T1311Z-ai-v1](changes/2026-11-18T1311Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-18T1712Z-swap-quickswap-v1](changes/2026-11-18T1712Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapExplorerService`. **Breaking.**
- [2026-11-18T1926Z-chain-withdraw-v1](changes/2026-11-18T1926Z-chain-withdraw-v1.md): added `chain.withdraw.v1.WithdrawService`.
- [2026-11-18T2219Z-swap-quickswap-v1](changes/2026-11-18T2219Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-11-18T2248Z-swap-quickswap-v1](changes/2026-11-18T2248Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-18T2331Z-swap-quickswap-v1](changes/2026-11-18T2331Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapExplorerService`. **Breaking.**
- [2026-11-18T2337Z-auth-v1](changes/2026-11-18T2337Z-auth-v1.md): changed `auth.v1.ApiKeyService`, `auth.v1.PolicyService`, `auth.v1.SocialVerificationService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-11-19T0104Z-orders-v1](changes/2026-11-19T0104Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-19T0118Z-auth-v1](changes/2026-11-19T0118Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.AddressBookService`. **Breaking.**
- [2026-11-19T0138Z-auth-v1](changes/2026-11-19T0138Z-auth-v1.md): changed `auth.v1.ConnectedAppService`. **Breaking.**
- [2026-11-19T0234Z-changelog-v1](changes/2026-11-19T0234Z-changelog-v1.md): changed `changelog.v1.ChangelogService`.
- [2026-11-19T0242Z-swap-quickswap-v1](changes/2026-11-19T0242Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-19T0354Z-swap-quickswap-v1](changes/2026-11-19T0354Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-19T0400Z-swap-quickswap-v1](changes/2026-11-19T0400Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-19T0745Z-transfer-v1](changes/2026-11-19T0745Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`. **Breaking.**
- [2026-11-19T0800Z-ledger-read-v1](changes/2026-11-19T0800Z-ledger-read-v1.md): added `ledger.read.v1.LedgerReadService`.
- [2026-11-19T0800Z-marketdata-v1](changes/2026-11-19T0800Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-11-19T1039Z-orders-v1](changes/2026-11-19T1039Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-19T1107Z-swap-quickswap-v1](changes/2026-11-19T1107Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-19T1231Z-triggers-v1](changes/2026-11-19T1231Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-19T1252Z-ai-v1](changes/2026-11-19T1252Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-19T1534Z-marketdata-v1](changes/2026-11-19T1534Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.

## 2026-11-19 — develop-20261119T002706Z

add connected apps, admin API keys, trigger-aware cancel-all and one order book depth vocabulary.

- [2026-11-16T2233Z-orders-v1](changes/2026-11-16T2233Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-17T0521Z-auth-v1](changes/2026-11-17T0521Z-auth-v1.md): changed `auth.v1.PolicyService`, `ai.v1.AssistantService`, `alerts.v1.PriceAlertService`, `auth.v1.AddressBookService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.guard.v1.GuardSignerService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `checkpoints.v1.CheckpointService`, `marketdata.v1.HeatmapService`, `marketdata.v1.MarketDataService`, `notifications.v1.NotificationService`, `orders.v1.OrdersService`, `ratelimit.v1.RateLimitService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapService`, `triggers.v1.TriggersService`, `vip.v1.VIPService`.
- [2026-11-17T0646Z-auth-v1](changes/2026-11-17T0646Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.ApiKeyService`. **Breaking.**
- [2026-11-17T0721Z-auth-v1](changes/2026-11-17T0721Z-auth-v1.md): changed `auth.v1.ApiKeyService`, `auth.v1.PolicyService`, `notifications.v1.NotificationService`.
- [2026-11-17T0729Z-auth-v1](changes/2026-11-17T0729Z-auth-v1.md): added `auth.v1.AuthService`.
- [2026-11-17T0734Z-ratelimit-v1](changes/2026-11-17T0734Z-ratelimit-v1.md): changed `ratelimit.v1.RateLimitService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `fees.v1.FeeService`. **Breaking.**
- [2026-11-17T0804Z-ledger-read-v1](changes/2026-11-17T0804Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-17T0833Z-orders-v1](changes/2026-11-17T0833Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-17T1055Z-notifications-v1](changes/2026-11-17T1055Z-notifications-v1.md): added `notifications.v1.NotificationService`.
- [2026-11-17T1154Z-orderbook-v1](changes/2026-11-17T1154Z-orderbook-v1.md): changed `orderbook.v1.OrderbookService`, `marketdata.v1.HeatmapService`. **Breaking.**
- [2026-11-17T1314Z-chain-lifecycle-v1](changes/2026-11-17T1314Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-11-17T1506Z-swap-quickswap-v1](changes/2026-11-17T1506Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-17T1538Z-auth-v1](changes/2026-11-17T1538Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.ApiKeyService`, `auth.v1.AddressBookService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-17T1637Z-orders-v1](changes/2026-11-17T1637Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `auth.v1.PolicyService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `claims.v1.ClaimsService`. **Breaking.**
- [2026-11-18T0609Z-auth-v1](changes/2026-11-18T0609Z-auth-v1.md): added `auth.v1.ConnectedAppService`, `auth.v1.AuthService`.
- [2026-11-18T0625Z-polyester-api-v1](changes/2026-11-18T0625Z-polyester-api-v1.md): changed `alerts.v1.PriceAlertService`, `auth.v1.AccountActivityService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `chain.zipper.v1.ZipperService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `marketdata.v1.HeatmapService`, `marketdata.v1.MarketDataService`, `marketoverview.v1.MarketOverviewService`, `notifications.v1.NotificationService`, `orderbook.v1.OrderbookService`, `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `ratelimit.v1.RateLimitService`, `rewards.v1.RewardCampaignService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`, `swap.v1.SwapService`, `system.v1.SystemService`, `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`, `vip.v1.VIPService`.
- [2026-11-18T0625Z-swap-quickswap-v1](changes/2026-11-18T0625Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-18T0840Z-swap-quickswap-v1](changes/2026-11-18T0840Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-18T0901Z-auth-v1](changes/2026-11-18T0901Z-auth-v1.md): removed `auth.v1.MFAService`, `auth.v1.ApiKeyService`, `auth.v1.SocialVerificationService`, `ai.v1.AssistantService`, `transfer.v1.InternalTransferService`, `chain.withdraw.v1.WithdrawService`. **Breaking.**
- [2026-11-18T0935Z-transfer-v1](changes/2026-11-18T0935Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**

## 2026-11-18 — develop-20261118T075251Z

0.93.5: account activity history, QuickSwap explorer and statistics, asset market statistics, server time, cancellable statement exports with download links, internal transfer batch reads, recent MFA checks, assistant images and own model keys, Telegram price alerts and catalog-named REST error codes.

- [2026-11-15T2229Z-ledger-read-v1](changes/2026-11-15T2229Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-15T2235Z-ai-v1](changes/2026-11-15T2235Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-15T2259Z-triggers-v1](changes/2026-11-15T2259Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-15T2316Z-chain-zipper-v1](changes/2026-11-15T2316Z-chain-zipper-v1.md): changed `chain.zipper.v1.ZipperService`. **Breaking.**
- [2026-11-16T0018Z-chain-withdraw-v1](changes/2026-11-16T0018Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-16T0055Z-triggers-v1](changes/2026-11-16T0055Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-16T0106Z-orders-v1](changes/2026-11-16T0106Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-16T0107Z-triggers-v1](changes/2026-11-16T0107Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0142Z-tradews-v1](changes/2026-11-16T0142Z-tradews-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0153Z-ledger-read-v1](changes/2026-11-16T0153Z-ledger-read-v1.md): removed `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-11-16T0221Z-marketdata-v1](changes/2026-11-16T0221Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `ledger.read.v1.LedgerReadService`, `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.guard.v1.GuardSignerService`, `swap.v1.SwapService`, `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountService`. **Breaking.**
- [2026-11-16T0238Z-chain-lifecycle-v1](changes/2026-11-16T0238Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`, `ledger.read.v1.StatementExportService`, `rewards.v1.RewardCampaignService`. **Breaking.**
- [2026-11-16T0257Z-auth-v1](changes/2026-11-16T0257Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.PolicyService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `auth.v1.SubaccountRoleService`, `auth.v1.AddressBookService`, `vip.v1.VIPService`, `ratelimit.v1.RateLimitService`, `fees.v1.FeeService`, `checkpoints.v1.CheckpointService`. **Breaking.**
- [2026-11-16T0333Z-orders-v1](changes/2026-11-16T0333Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0349Z-triggers-v1](changes/2026-11-16T0349Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-16T0350Z-orders-v1](changes/2026-11-16T0350Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-16T0409Z-orders-v1](changes/2026-11-16T0409Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-16T0421Z-swap-quickswap-v1](changes/2026-11-16T0421Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-16T0458Z-auth-v1](changes/2026-11-16T0458Z-auth-v1.md): changed `auth.v1.SocialVerificationService`.
- [2026-11-16T0502Z-swap-quickswap-v1](changes/2026-11-16T0502Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-16T0600Z-orders-v1](changes/2026-11-16T0600Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0706Z-auth-v1](changes/2026-11-16T0706Z-auth-v1.md): changed `auth.v1.PolicyService`, `notifications.v1.NotificationService`.
- [2026-11-16T0745Z-triggers-v1](changes/2026-11-16T0745Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-11-16T1056Z-swap-quickswap-v1](changes/2026-11-16T1056Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-16T1058Z-swap-quickswap-v1](changes/2026-11-16T1058Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-16T1804Z-swap-quickswap-v1](changes/2026-11-16T1804Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-11-16T1806Z-ledger-read-v1](changes/2026-11-16T1806Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-16T1806Z-orders-v1](changes/2026-11-16T1806Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-16T1806Z-transfer-v1](changes/2026-11-16T1806Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-11-16T1825Z-chain-analytics-v1](changes/2026-11-16T1825Z-chain-analytics-v1.md): changed `chain.analytics.v1.ChainAnalyticsService`. **Breaking.**
- [2026-11-16T1825Z-chain-deposit-v1](changes/2026-11-16T1825Z-chain-deposit-v1.md): changed `chain.deposit.v1.DepositAddressService`. **Breaking.**
- [2026-11-16T1825Z-chain-guard-v1](changes/2026-11-16T1825Z-chain-guard-v1.md): changed `chain.guard.v1.GuardSignerService`. **Breaking.**
- [2026-11-16T1825Z-chain-lifecycle-v1](changes/2026-11-16T1825Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`, `chain.zipper.v1.ZipperService`. **Breaking.**
- [2026-11-16T1825Z-chain-withdraw-v1](changes/2026-11-16T1825Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`. **Breaking.**
- [2026-11-16T1825Z-claims-v1](changes/2026-11-16T1825Z-claims-v1.md): changed `claims.v1.ClaimsService`. **Breaking.**
- [2026-11-16T1825Z-ledger-read-v1](changes/2026-11-16T1825Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-11-16T1922Z-swap-quickswap-v1](changes/2026-11-16T1922Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-11-16T2034Z-chain-withdraw-v1](changes/2026-11-16T2034Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-16T2054Z-ledger-read-v1](changes/2026-11-16T2054Z-ledger-read-v1.md): removed `ledger.read.v1.StatementExportService`. **Breaking.**
- [2026-11-16T2115Z-alerts-v1](changes/2026-11-16T2115Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-11-16T2117Z-transfer-v1](changes/2026-11-16T2117Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-11-16T2129Z-orders-v1](changes/2026-11-16T2129Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-16T2154Z-swap-quickswap-v1](changes/2026-11-16T2154Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-11-16T2205Z-swap-quickswap-v1](changes/2026-11-16T2205Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapExplorerService`.
- [2026-11-16T2236Z-ai-v1](changes/2026-11-16T2236Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-16T2325Z-ai-v1](changes/2026-11-16T2325Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-16T2346Z-ledger-read-v1](changes/2026-11-16T2346Z-ledger-read-v1.md): changed `ledger.read.v1.StatementExportService`.
- [2026-11-17T0016Z-chain-withdraw-v1](changes/2026-11-17T0016Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`. **Breaking.**
- [2026-11-17T0021Z-orders-v1](changes/2026-11-17T0021Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-11-17T0041Z-notifications-v1](changes/2026-11-17T0041Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-11-17T0042Z-transfer-v1](changes/2026-11-17T0042Z-transfer-v1.md): added `transfer.v1.InternalTransferService`, `ledger.read.v1.LedgerReadService`.
- [2026-11-17T0053Z-ai-v1](changes/2026-11-17T0053Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-17T0107Z-auth-v1](changes/2026-11-17T0107Z-auth-v1.md): changed `auth.v1.MFAService`, `auth.v1.ApiKeyService`, `auth.v1.SocialVerificationService`, `ai.v1.AssistantService`. **Breaking.**
- [2026-11-17T0315Z-ledger-read-v1](changes/2026-11-17T0315Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `chain.lifecycle.v1.LifecycleReadService`. **Breaking.**
- [2026-11-17T0320Z-auth-v1](changes/2026-11-17T0320Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.SubaccountService`, `auth.v1.AddressBookService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `rewards.v1.RewardCampaignService`, `alerts.v1.PriceAlertService`, `notifications.v1.NotificationService`. **Breaking.**
- [2026-11-17T0438Z-system-v1](changes/2026-11-17T0438Z-system-v1.md): added `system.v1.SystemService`.
- [2026-11-17T0457Z-marketdata-v1](changes/2026-11-17T0457Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-11-17T0509Z-auth-v1](changes/2026-11-17T0509Z-auth-v1.md): changed `auth.v1.PolicyService`.
- [2026-11-17T0510Z-orders-v1](changes/2026-11-17T0510Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-17T0510Z-transfer-v1](changes/2026-11-17T0510Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`. **Breaking.**
- [2026-11-17T0533Z-swap-quickswap-v1](changes/2026-11-17T0533Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-17T0536Z-tradews-v1](changes/2026-11-17T0536Z-tradews-v1.md): changed `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `alerts.v1.PriceAlertService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`, `chain.zipper.v1.ZipperService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `ledger.read.v1.LedgerReadService`, `ledger.read.v1.StatementExportService`, `marketdata.v1.HeatmapService`, `marketdata.v1.MarketDataService`, `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `ratelimit.v1.RateLimitService`, `rewards.v1.RewardCampaignService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`, `swap.v1.SwapService`, `system.v1.SystemService`, `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`, `vip.v1.VIPService`. **Breaking.**
- [2026-11-17T0556Z-ai-v1](changes/2026-11-17T0556Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-17T0637Z-orders-v1](changes/2026-11-17T0637Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-17T0650Z-orders-v1](changes/2026-11-17T0650Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `orderbook.v1.OrderbookService`, `marketdata.v1.MarketDataService`, `marketoverview.v1.MarketOverviewService`, `ledger.read.v1.LedgerReadService`, `fees.v1.FeeService`, `ratelimit.v1.RateLimitService`, `auth.v1.PolicyService`, `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `claims.v1.ClaimsService`, `changelog.v1.ChangelogService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.zipper.v1.ZipperService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-17T0701Z-auth-v1](changes/2026-11-17T0701Z-auth-v1.md): changed `auth.v1.AccountActivityService`, `auth.v1.SubaccountViewService`, `auth.v1.PolicyService`.

## 2026-11-16 — develop-20261116T135944Z

0.93.4: configurable deeper order book depth, SBE market data stream, strict REST decimals, retryable 503s and consistent error codes.

- [2026-11-15T1206Z-orders-v1](changes/2026-11-15T1206Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `transfer.v1.InternalTransferService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `auth.v1.PolicyService`. **Breaking.**
- [2026-11-15T1338Z-triggers-v1](changes/2026-11-15T1338Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-15T1545Z-triggers-v1](changes/2026-11-15T1545Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-15T2058Z-orderbook-v1](changes/2026-11-15T2058Z-orderbook-v1.md): removed `orderbook.v1.OrderbookService`. **Breaking.**
- [2026-11-15T2125Z-marketdata-v1](changes/2026-11-15T2125Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-11-15T2226Z-ledger-read-v1](changes/2026-11-15T2226Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-15T2234Z-orders-v1](changes/2026-11-15T2234Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-15T2309Z-orders-v1](changes/2026-11-15T2309Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`, `marketdata.v1.MarketDataService`, `marketoverview.v1.MarketOverviewService`, `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.analytics.v1.ChainAnalyticsService`, `transfer.v1.InternalTransferService`, `transfer.v1.DustConversionService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `claims.v1.ClaimsService`, `ledger.read.v1.StatementExportService`, `rewards.v1.RewardCampaignService`, `auth.v1.ApiKeyService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.SubaccountService`, `auth.v1.ProfileService`.
- [2026-11-15T2326Z-orders-v1](changes/2026-11-15T2326Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `auth.v1.AuthService`, `auth.v1.SubaccountService`, `chain.withdraw.v1.WithdrawService`, `transfer.v1.InternalTransferService`, `ledger.read.v1.LedgerReadService`.
- [2026-11-15T2331Z-triggers-v1](changes/2026-11-15T2331Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0009Z-polyester-ratelimit-v1](changes/2026-11-16T0009Z-polyester-ratelimit-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `auth.v1.AuthService`, `claims.v1.ClaimsService`, `chain.withdraw.v1.WithdrawService`, `changelog.v1.ChangelogService`. **Breaking.**
- [2026-11-16T0149Z-orders-v1](changes/2026-11-16T0149Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-16T0332Z-tradews-v1](changes/2026-11-16T0332Z-tradews-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-16T0431Z-swap-quickswap-v1](changes/2026-11-16T0431Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-11-16T0438Z-auth-v1](changes/2026-11-16T0438Z-auth-v1.md): changed `auth.v1.AuthService`.
- [2026-11-16T0442Z-swap-quickswap-v1](changes/2026-11-16T0442Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`. **Breaking.**

## 2026-11-15 — develop-20261115T203428Z

batch internal transfers, dust conversion, statement export files, exact balance history and network suspension handling.

- [2026-11-13T0304Z-ledger-read-v1](changes/2026-11-13T0304Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-13T0324Z-transfer-v1](changes/2026-11-13T0324Z-transfer-v1.md): added `transfer.v1.InternalTransferService`.
- [2026-11-14T0501Z-ledger-read-v1](changes/2026-11-14T0501Z-ledger-read-v1.md): removed `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-14T0829Z-swap-quickswap-v1](changes/2026-11-14T0829Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-14T1019Z-tradews-v1](changes/2026-11-14T1019Z-tradews-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-14T1133Z-auth-v1](changes/2026-11-14T1133Z-auth-v1.md): removed `auth.v1.ProfileService`, `auth.v1.SocialVerificationService`. **Breaking.**
- [2026-11-14T1217Z-transfer-v1](changes/2026-11-14T1217Z-transfer-v1.md): added `transfer.v1.DustConversionService`, `transfer.v1.InternalTransferService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-11-14T1320Z-swap-quickswap-v1](changes/2026-11-14T1320Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `chain.withdraw.v1.WithdrawService`, `chain.zipper.v1.ZipperService`.
- [2026-11-14T1410Z-ledger-read-v1](changes/2026-11-14T1410Z-ledger-read-v1.md): added `ledger.read.v1.StatementExportService`.
- [2026-11-14T1612Z-chain-withdraw-v1](changes/2026-11-14T1612Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `swap.quickswap.v1.QuickSwapBrokerService`, `chain.zipper.v1.ZipperService`.
- [2026-11-14T1718Z-chain-lifecycle-v1](changes/2026-11-14T1718Z-chain-lifecycle-v1.md): removed `chain.lifecycle.v1.LifecycleReadService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`, `auth.v1.ApiKeyService`. **Breaking.**
- [2026-11-14T1720Z-auth-v1](changes/2026-11-14T1720Z-auth-v1.md): changed `auth.v1.SocialVerificationService`. **Breaking.**
- [2026-11-14T1805Z-swap-quickswap-v1](changes/2026-11-14T1805Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-14T1913Z-swap-quickswap-v1](changes/2026-11-14T1913Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-11-14T2158Z-swap-quickswap-v1](changes/2026-11-14T2158Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-11-15T0140Z-swap-quickswap-v1](changes/2026-11-15T0140Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-15T0411Z-swap-quickswap-v1](changes/2026-11-15T0411Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`. **Breaking.**
- [2026-11-15T0719Z-triggers-v1](changes/2026-11-15T0719Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-15T0733Z-ai-v1](changes/2026-11-15T0733Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-15T0736Z-chain-lifecycle-v1](changes/2026-11-15T0736Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-11-15T0813Z-ratelimit-v1](changes/2026-11-15T0813Z-ratelimit-v1.md): changed `ratelimit.v1.RateLimitService`.
- [2026-11-15T0833Z-auth-v1](changes/2026-11-15T0833Z-auth-v1.md): changed `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountService`.
- [2026-11-15T0856Z-orders-v1](changes/2026-11-15T0856Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-15T1000Z-auth-v1](changes/2026-11-15T1000Z-auth-v1.md): changed `auth.v1.PolicyService`.
- [2026-11-15T1040Z-chain-withdraw-v1](changes/2026-11-15T1040Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.deposit.v1.DepositAddressService`.
- [2026-11-15T1140Z-auth-v1](changes/2026-11-15T1140Z-auth-v1.md): changed `auth.v1.SubaccountService`.
- [2026-11-15T1345Z-orders-v1](changes/2026-11-15T1345Z-orders-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.

## 2026-11-14 — develop-20261114T094652Z

account statement exports, maintenance and incident status, asset information and deposit and withdrawal route status.

- [2026-11-11T2248Z-triggers-v1](changes/2026-11-11T2248Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-12T2020Z-ledger-read-v1](changes/2026-11-12T2020Z-ledger-read-v1.md): added `ledger.read.v1.LedgerReadService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`.
- [2026-11-12T2044Z-system-v1](changes/2026-11-12T2044Z-system-v1.md): added `system.v1.SystemService`.
- [2026-11-12T2111Z-marketdata-v1](changes/2026-11-12T2111Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-11-12T2235Z-ledger-read-v1](changes/2026-11-12T2235Z-ledger-read-v1.md): added `ledger.read.v1.LedgerReadService`.
- [2026-11-13T0003Z-swap-quickswap-v1](changes/2026-11-13T0003Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-13T0117Z-ledger-read-v1](changes/2026-11-13T0117Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-13T0209Z-auth-v1](changes/2026-11-13T0209Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-13T0214Z-auth-v1](changes/2026-11-13T0214Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-13T0228Z-swap-quickswap-v1](changes/2026-11-13T0228Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-13T0258Z-chain-zipper-v1](changes/2026-11-13T0258Z-chain-zipper-v1.md): added `chain.zipper.v1.ZipperService`.
- [2026-11-13T0308Z-changelog-v1](changes/2026-11-13T0308Z-changelog-v1.md): changed `changelog.v1.ChangelogService`.

## 2026-11-13 — develop-20261113T013449Z

release deployment groups, assistant controls and precise trading and funding histories.

- [2026-11-11T0421Z-ai-v1](changes/2026-11-11T0421Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-11T2227Z-triggers-v1](changes/2026-11-11T2227Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-12T0043Z-ledger-v1](changes/2026-11-12T0043Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-12T0054Z-orders-v1](changes/2026-11-12T0054Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-12T0105Z-auth-v1](changes/2026-11-12T0105Z-auth-v1.md): changed `auth.v1.ApiKeyService`.
- [2026-11-12T0106Z-ai-v1](changes/2026-11-12T0106Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-12T0155Z-chain-lifecycle-v1](changes/2026-11-12T0155Z-chain-lifecycle-v1.md): changed `auth.v1.AddressBookService`, `auth.v1.ApiKeyService`, `auth.v1.AuthService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountRoleService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.deposit.v1.DepositAddressService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.WithdrawService`, `chain.zipper.v1.ZipperService`, `changelog.v1.ChangelogService`, `checkpoints.v1.CheckpointService`, `claims.v1.ClaimsService`, `fees.v1.FeeService`, `marketoverview.v1.MarketOverviewService`, `ratelimit.v1.RateLimitService`, `rewards.v1.RewardCampaignService`, `system.v1.SystemService`, `transfer.v1.InternalTransferService`, `triggers.v1.TriggersService`, `vip.v1.VIPService`. **Breaking.**
- [2026-11-12T0205Z-ledger-read-v1](changes/2026-11-12T0205Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-12T0211Z-marketoverview-v1](changes/2026-11-12T0211Z-marketoverview-v1.md): changed `marketoverview.v1.MarketOverviewService`, `orderbook.v1.OrderbookService`. **Breaking.**
- [2026-11-12T0310Z-ai-v1](changes/2026-11-12T0310Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-12T0428Z-orders-v1](changes/2026-11-12T0428Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-12T0507Z-auth-v1](changes/2026-11-12T0507Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.SubaccountService`, `auth.v1.AddressBookService`, `auth.v1.ResolveService`, `auth.v1.SocialVerificationService`, `claims.v1.ClaimsService`, `rewards.v1.RewardCampaignService`. **Breaking.**
- [2026-11-12T0646Z-ai-v1](changes/2026-11-12T0646Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-12T0654Z-changelog-v1](changes/2026-11-12T0654Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-12T0826Z-notifications-v1](changes/2026-11-12T0826Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-11-12T1358Z-chain-lifecycle-v1](changes/2026-11-12T1358Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`.
- [2026-11-12T1522Z-chain-lifecycle-v1](changes/2026-11-12T1522Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.AutoWithdrawService`.

## 2026-11-12 — develop-20261112T092748Z

trading contract for release 0.93.0: OCO, iceberg and pegged orders, quote-proceeds sizing, receive windows, price bands and public trigger IDs.

- [2026-11-04T0745Z-orders-v1](changes/2026-11-04T0745Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-07T1626Z-triggers-v1](changes/2026-11-07T1626Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-07T2159Z-marketdata-v1](changes/2026-11-07T2159Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`, `orders.v1.OrdersReadService`.
- [2026-11-07T2213Z-tradews-v1](changes/2026-11-07T2213Z-tradews-v1.md): added `orders.v1.OrdersService`.
- [2026-11-07T2310Z-orders-v1](changes/2026-11-07T2310Z-orders-v1.md): added `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`.
- [2026-11-07T2315Z-orders-v1](changes/2026-11-07T2315Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-08T0251Z-tradews-v1](changes/2026-11-08T0251Z-tradews-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-08T0634Z-orders-v1](changes/2026-11-08T0634Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-08T2026Z-orders-v1](changes/2026-11-08T2026Z-orders-v1.md): added `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-11-08T2040Z-orders-v1](changes/2026-11-08T2040Z-orders-v1.md): added `orders.v1.OrdersService`. **Breaking.**
- [2026-11-08T2220Z-triggers-v1](changes/2026-11-08T2220Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-11-08T2256Z-orders-v1](changes/2026-11-08T2256Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-09T1435Z-ledger-read-v1](changes/2026-11-09T1435Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-09T1527Z-triggers-v1](changes/2026-11-09T1527Z-triggers-v1.md): added `triggers.v1.TriggersService`.
- [2026-11-09T1555Z-swap-quickswap-v1](changes/2026-11-09T1555Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapService`.
- [2026-11-10T0141Z-tradews-v1](changes/2026-11-10T0141Z-tradews-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-10T0504Z-orders-v1](changes/2026-11-10T0504Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-10T0734Z-orders-v1](changes/2026-11-10T0734Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-10T1048Z-ai-v1](changes/2026-11-10T1048Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-10T1344Z-notifications-v1](changes/2026-11-10T1344Z-notifications-v1.md): added `notifications.v1.NotificationService`.
- [2026-11-10T1436Z-notifications-v1](changes/2026-11-10T1436Z-notifications-v1.md): changed `notifications.v1.NotificationService`.
- [2026-11-11T0047Z-alerts-v1](changes/2026-11-11T0047Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`, `auth.v1.PolicyService`. **Breaking.**
- [2026-11-11T0139Z-orders-v1](changes/2026-11-11T0139Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-11T0210Z-orders-v1](changes/2026-11-11T0210Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-11T0412Z-swap-quickswap-v1](changes/2026-11-11T0412Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-11T0552Z-ledger-v1](changes/2026-11-11T0552Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`.
- [2026-11-11T0619Z-swap-quickswap-v1](changes/2026-11-11T0619Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-11T2140Z-triggers-v1](changes/2026-11-11T2140Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-11T2224Z-orders-v1](changes/2026-11-11T2224Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-11T2240Z-changelog-v1](changes/2026-11-11T2240Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-11T2306Z-tradews-v1](changes/2026-11-11T2306Z-tradews-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-12T0542Z-swap-quickswap-v1](changes/2026-11-12T0542Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`, `auth.v1.SubaccountViewService`.

## 2026-11-11 — develop-20261111T051900Z

API-key account permissions, single-use WebSocket login nonces, timed SBE order requests, a version endpoint, pausable auto-withdraw rules, QuickSwap broker payouts and referrals, and the assistant and price alerts on devnet.

- [2026-11-08T1229Z-ai-v1](changes/2026-11-08T1229Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-08T1609Z-auth-v1](changes/2026-11-08T1609Z-auth-v1.md): added `auth.v1.SocialVerificationService`.
- [2026-11-08T1621Z-ai-v1](changes/2026-11-08T1621Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-08T2042Z-auth-v1](changes/2026-11-08T2042Z-auth-v1.md): added `auth.v1.ApiKeyService`, `auth.v1.PolicyService`, `auth.v1.SubaccountService`.
- [2026-11-08T2050Z-alerts-v1](changes/2026-11-08T2050Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`, `ai.v1.AssistantService`. **Breaking.**
- [2026-11-08T2356Z-polyester-ratelimit-v1](changes/2026-11-08T2356Z-polyester-ratelimit-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-09T0500Z-alerts-v1](changes/2026-11-09T0500Z-alerts-v1.md): changed `alerts.v1.PriceAlertService`.
- [2026-11-09T0920Z-ai-v1](changes/2026-11-09T0920Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T0955Z-ai-v1](changes/2026-11-09T0955Z-ai-v1.md): changed `ai.v1.AssistantService`, `auth.v1.ApiKeyService`. **Breaking.**
- [2026-11-09T1120Z-ai-v1](changes/2026-11-09T1120Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T1205Z-marketdata-v1](changes/2026-11-09T1205Z-marketdata-v1.md): added `marketdata.v1.MarketDataService`.
- [2026-11-09T1239Z-ai-v1](changes/2026-11-09T1239Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T1242Z-ai-v1](changes/2026-11-09T1242Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-09T1411Z-ai-v1](changes/2026-11-09T1411Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T1415Z-ai-v1](changes/2026-11-09T1415Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T1517Z-ai-v1](changes/2026-11-09T1517Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-09T2154Z-ai-v1](changes/2026-11-09T2154Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-10T0036Z-auth-v1](changes/2026-11-10T0036Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `auth.v1.AddressBookService`, `chain.deposit.v1.DepositAddressService`, `chain.guard.v1.GuardSignerService`. **Breaking.**
- [2026-11-10T0104Z-ai-v1](changes/2026-11-10T0104Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-10T0127Z-system-v1](changes/2026-11-10T0127Z-system-v1.md): added `system.v1.SystemService`.
- [2026-11-10T0209Z-auth-v1](changes/2026-11-10T0209Z-auth-v1.md): changed `auth.v1.ApiKeyService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-11-10T0328Z-ai-v1](changes/2026-11-10T0328Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-10T0423Z-ai-v1](changes/2026-11-10T0423Z-ai-v1.md): added `ai.v1.AssistantService`.
- [2026-11-10T0426Z-swap-quickswap-v1](changes/2026-11-10T0426Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-10T0455Z-orders-v1](changes/2026-11-10T0455Z-orders-v1.md): added `orders.v1.OrdersService`.
- [2026-11-10T0524Z-ai-v1](changes/2026-11-10T0524Z-ai-v1.md): changed `ai.v1.AssistantService`.
- [2026-11-10T0615Z-swap-quickswap-v1](changes/2026-11-10T0615Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-10T0651Z-swap-quickswap-v1](changes/2026-11-10T0651Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-10T0816Z-swap-quickswap-v1](changes/2026-11-10T0816Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-10T0915Z-chain-withdraw-v1](changes/2026-11-10T0915Z-chain-withdraw-v1.md): removed `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`. **Breaking.**
- [2026-11-10T1157Z-swap-quickswap-v1](changes/2026-11-10T1157Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapReferralService`.
- [2026-11-10T1305Z-swap-quickswap-v1](changes/2026-11-10T1305Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-10T1402Z-chain-withdraw-v1](changes/2026-11-10T1402Z-chain-withdraw-v1.md): added `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-10T1511Z-swap-quickswap-v1](changes/2026-11-10T1511Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `chain.lifecycle.v1.LifecycleReadService`.
- [2026-11-10T1542Z-chain-withdraw-v1](changes/2026-11-10T1542Z-chain-withdraw-v1.md): added `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-10T1744Z-ledger-v1](changes/2026-11-10T1744Z-ledger-v1.md): added `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`.
- [2026-11-10T1824Z-swap-quickswap-v1](changes/2026-11-10T1824Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-10T1933Z-chain-lifecycle-v1](changes/2026-11-10T1933Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`.
- [2026-11-10T1949Z-chain-withdraw-v1](changes/2026-11-10T1949Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`.
- [2026-11-10T2232Z-orders-v1](changes/2026-11-10T2232Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-11T0411Z-swap-quickswap-v1](changes/2026-11-11T0411Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapBrokerService`, `swap.quickswap.v1.QuickSwapReferralService`.

## 2026-11-10 — develop-20261110T055512Z

API keys read account data with granular permissions, internal transfer lookup with flow IDs, network memo requirements, broker vault balances, cross-device reward acknowledgements and path and body ID mismatch errors.

- [2026-11-08T2129Z-orders-v1](changes/2026-11-08T2129Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-08T2135Z-transfer-v1](changes/2026-11-08T2135Z-transfer-v1.md): changed `transfer.v1.InternalTransferService`, `chain.withdraw.v1.WithdrawService`, `claims.v1.ClaimsService`, `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`, `auth.v1.PolicyService`.
- [2026-11-08T2157Z-claims-v1](changes/2026-11-08T2157Z-claims-v1.md): changed `claims.v1.ClaimsService`.
- [2026-11-08T2222Z-orders-v1](changes/2026-11-08T2222Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-08T2232Z-marketdata-v1](changes/2026-11-08T2232Z-marketdata-v1.md): changed `marketdata.v1.HeatmapService`.
- [2026-11-08T2245Z-auth-v1](changes/2026-11-08T2245Z-auth-v1.md): changed `auth.v1.MFAService`, `auth.v1.SubaccountService`, `auth.v1.PolicyService`, `auth.v1.AddressBookService`. **Breaking.**
- [2026-11-08T2305Z-auth-v1](changes/2026-11-08T2305Z-auth-v1.md): changed `auth.v1.PolicyService`.
- [2026-11-09T0345Z-orders-v1](changes/2026-11-09T0345Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-09T0958Z-ledger-v1](changes/2026-11-09T0958Z-ledger-v1.md): changed `ledger.read.v1.LedgerReadService`, `orders.v1.OrdersReadService`. **Breaking.**
- [2026-11-09T1438Z-rewards-v1](changes/2026-11-09T1438Z-rewards-v1.md): added `rewards.v1.RewardCampaignService`.
- [2026-11-09T1448Z-auth-v1](changes/2026-11-09T1448Z-auth-v1.md): changed `auth.v1.ApiKeyService`, `auth.v1.PolicyService`, `auth.v1.SubaccountRoleService`, `auth.v1.SocialVerificationService`, `vip.v1.VIPService`.
- [2026-11-09T1454Z-transfer-v1](changes/2026-11-09T1454Z-transfer-v1.md): added `transfer.v1.InternalTransferService`.
- [2026-11-09T1511Z-chain-zipper-v1](changes/2026-11-09T1511Z-chain-zipper-v1.md): added `chain.zipper.v1.ZipperService`, `swap.quickswap.v1.QuickSwapService`.
- [2026-11-09T1632Z-swap-quickswap-v1](changes/2026-11-09T1632Z-swap-quickswap-v1.md): added `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-09T1817Z-auth-v1](changes/2026-11-09T1817Z-auth-v1.md): changed `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.ResolveService`, `chain.withdraw.v1.WithdrawService`, `claims.v1.ClaimsService`, `checkpoints.v1.CheckpointService`, `rewards.v1.RewardCampaignService`. **Breaking.**
- [2026-11-09T2102Z-rewards-v1](changes/2026-11-09T2102Z-rewards-v1.md): changed `rewards.v1.RewardCampaignService`. **Breaking.**
- [2026-11-10T0200Z-swap-quickswap-v1](changes/2026-11-10T0200Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.

## 2026-11-08 — develop-20261108T161328Z

Received transfers in account flow lists, a trading WebSocket cancel-all-after command, per-request receive windows and per-key replay capacity.

- [2026-11-07T1512Z-chain-lifecycle-v1](changes/2026-11-07T1512Z-chain-lifecycle-v1.md): changed `chain.lifecycle.v1.LifecycleReadService`. **Breaking.**
- [2026-11-07T2151Z-tradews-v1](changes/2026-11-07T2151Z-tradews-v1.md): added `orders.v1.OrdersService`.
- [2026-11-07T2154Z-orders-v1](changes/2026-11-07T2154Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `auth.v1.AuthService`.
- [2026-11-08T0007Z-triggers-v1](changes/2026-11-08T0007Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-08T0338Z-auth-v1](changes/2026-11-08T0338Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `chain.guard.v1.GuardSignerService`, `swap.v1.SwapService`, `transfer.v1.InternalTransferService`.

## 2026-11-07 — develop-20261107T200655Z

Uniform request-size and rate-limit problems, editable changelog posts, QuickSwap small-amount outcomes and a wallet-already-linked sign-in error.

- [2026-11-04T1214Z-chain-deposit-v1](changes/2026-11-04T1214Z-chain-deposit-v1.md): changed `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `chain.guard.v1.GuardSignerService`, `swap.v1.SwapService`, `swap.quickswap.v1.QuickSwapService`, `transfer.v1.InternalTransferService`, `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `auth.v1.PolicyService`, `auth.v1.AddressBookService`, `fees.v1.FeeService`, `checkpoints.v1.CheckpointService`. **Breaking.**
- [2026-11-04T1630Z-ledger-read-v1](changes/2026-11-04T1630Z-ledger-read-v1.md): changed `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-04T1633Z-triggers-v1](changes/2026-11-04T1633Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-05T1045Z-auth-v1](changes/2026-11-05T1045Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.AddressBookService`, `auth.v1.MFAService`, `auth.v1.PolicyService`, `auth.v1.ProfileService`, `auth.v1.SocialVerificationService`, `auth.v1.SubaccountService`. **Breaking.**
- [2026-11-05T1248Z-chain-withdraw-v1](changes/2026-11-05T1248Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `transfer.v1.InternalTransferService`, `auth.v1.PolicyService`.
- [2026-11-05T1252Z-auth-v1](changes/2026-11-05T1252Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.SubaccountRoleService`, `vip.v1.VIPService`, `ratelimit.v1.RateLimitService`, `changelog.v1.ChangelogService`. **Breaking.**
- [2026-11-05T1327Z-orders-v1](changes/2026-11-05T1327Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-11-05T1425Z-orders-v1](changes/2026-11-05T1425Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `auth.v1.AuthService`, `auth.v1.SubaccountRoleService`, `vip.v1.VIPService`, `ratelimit.v1.RateLimitService`, `changelog.v1.ChangelogService`. **Breaking.**
- [2026-11-05T1442Z-swap-quickswap-v1](changes/2026-11-05T1442Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-05T2125Z-swap-quickswap-v1](changes/2026-11-05T2125Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-05T2145Z-marketoverview-v1](changes/2026-11-05T2145Z-marketoverview-v1.md): changed `marketoverview.v1.MarketOverviewService`.
- [2026-11-05T2208Z-swap-quickswap-v1](changes/2026-11-05T2208Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-05T2224Z-changelog-v1](changes/2026-11-05T2224Z-changelog-v1.md): changed `changelog.v1.ChangelogService`.
- [2026-11-05T2300Z-swap-quickswap-v1](changes/2026-11-05T2300Z-swap-quickswap-v1.md): changed `swap.quickswap.v1.QuickSwapService`.
- [2026-11-06T0002Z-triggers-v1](changes/2026-11-06T0002Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-07T1018Z-auth-v1](changes/2026-11-07T1018Z-auth-v1.md): changed `auth.v1.AuthService`.

## 2026-11-04 — develop-20261104T112923Z

Fee reserve rates and breakdown, removal of the holds list, canonical REST problem types and stricter trigger checks.

- [2026-11-03T1601Z-orders-v1](changes/2026-11-03T1601Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-03T1601Z-triggers-v1](changes/2026-11-03T1601Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-03T1943Z-auth-v1](changes/2026-11-03T1943Z-auth-v1.md): changed `auth.v1.AuthService`, `auth.v1.PolicyService`, `auth.v1.SubaccountViewService`, `auth.v1.SubaccountRoleService`, `chain.lifecycle.v1.LifecycleReadService`, `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`.
- [2026-11-03T2227Z-triggers-v1](changes/2026-11-03T2227Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`.
- [2026-11-04T0002Z-triggers-v1](changes/2026-11-04T0002Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-04T0020Z-triggers-v1](changes/2026-11-04T0020Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersService`. **Breaking.**
- [2026-11-04T0201Z-orders-v1](changes/2026-11-04T0201Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`, `marketdata.v1.MarketDataService`, `triggers.v1.TriggersService`, `ledger.read.v1.LedgerReadService`, `fees.v1.FeeService`, `ratelimit.v1.RateLimitService`, `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `transfer.v1.InternalTransferService`.
- [2026-11-04T0211Z-ledger-read-v1](changes/2026-11-04T0211Z-ledger-read-v1.md): removed `ledger.read.v1.LedgerReadService`. **Breaking.**
- [2026-11-04T0229Z-fees-v1](changes/2026-11-04T0229Z-fees-v1.md): added `fees.v1.FeeService`.
- [2026-11-04T0312Z-triggers-v1](changes/2026-11-04T0312Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-04T0421Z-triggers-v1](changes/2026-11-04T0421Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-04T0430Z-claims-v1](changes/2026-11-04T0430Z-claims-v1.md): changed `claims.v1.ClaimsService`, `swap.quickswap.v1.QuickSwapService`, `swap.quickswap.v1.QuickSwapBrokerService`, `chain.analytics.v1.ChainAnalyticsService`, `chain.deposit.v1.DepositAddressService`, `chain.lifecycle.v1.LifecycleReadService`, `chain.zipper.v1.ZipperService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `transfer.v1.InternalTransferService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-04T0604Z-transfer-v1](changes/2026-11-04T0604Z-transfer-v1.md): added `transfer.v1.InternalTransferService`, `chain.deposit.v1.DepositAddressService`, `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `rewards.v1.RewardCampaignService`, `auth.v1.AuthService`, `auth.v1.ApiKeyService`, `auth.v1.SubaccountService`, `auth.v1.SubaccountViewService`, `auth.v1.SubaccountRoleService`, `auth.v1.PolicyService`, `auth.v1.AddressBookService`, `vip.v1.VIPService`, `ratelimit.v1.RateLimitService`, `fees.v1.FeeService`, `checkpoints.v1.CheckpointService`.

## 2026-11-03 — develop-20261103T203939Z

Self-trade prevention for attached exits, sub-account balances and consistent REST trigger fields.

- [2026-11-03T0019Z-orders-v1](changes/2026-11-03T0019Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-03T0209Z-auth-v1](changes/2026-11-03T0209Z-auth-v1.md): changed `auth.v1.SubaccountViewService`.
- [2026-11-03T0259Z-orders-v1](changes/2026-11-03T0259Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-03T1149Z-orders-v1](changes/2026-11-03T1149Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-03T1158Z-triggers-v1](changes/2026-11-03T1158Z-triggers-v1.md): changed `triggers.v1.TriggersService`. **Breaking.**
- [2026-11-03T1911Z-orders-v1](changes/2026-11-03T1911Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-03T1911Z-triggers-v1](changes/2026-11-03T1911Z-triggers-v1.md): changed `triggers.v1.TriggersService`.

## 2026-11-03 — develop-20261103T152920Z

Exact order execution totals, refused trigger fire events and API key authentication error codes.

- [2026-11-02T0050Z-orders-v1](changes/2026-11-02T0050Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-02T0208Z-auth-v1](changes/2026-11-02T0208Z-auth-v1.md): changed `auth.v1.SubaccountService`. **Breaking.**
- [2026-11-02T1348Z-orders-v1](changes/2026-11-02T1348Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`.
- [2026-11-02T1520Z-changelog-v1](changes/2026-11-02T1520Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-02T1534Z-triggers-v1](changes/2026-11-02T1534Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-02T1650Z-orders-v1](changes/2026-11-02T1650Z-orders-v1.md): changed `orders.v1.OrdersService`, `orders.v1.OrdersReadService`.
- [2026-11-02T1721Z-triggers-v1](changes/2026-11-02T1721Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-02T1734Z-chain-withdraw-v1](changes/2026-11-02T1734Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.AutoWithdrawService`, `chain.withdraw.v1.WithdrawService`.
- [2026-11-02T1743Z-marketoverview-v1](changes/2026-11-02T1743Z-marketoverview-v1.md): changed `marketoverview.v1.MarketOverviewService`.
- [2026-11-02T1747Z-auth-v1](changes/2026-11-02T1747Z-auth-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`, `ledger.read.v1.LedgerReadService`.
- [2026-11-02T1755Z-chain-withdraw-v1](changes/2026-11-02T1755Z-chain-withdraw-v1.md): changed `chain.withdraw.v1.WithdrawService`, `chain.withdraw.v1.AutoWithdrawService`, `ledger.read.v1.LedgerReadService`, `chain.guard.v1.GuardSignerService`, `vip.v1.VIPService`, `checkpoints.v1.CheckpointService`, `auth.v1.SubaccountRoleService`. **Breaking.**
- [2026-11-02T1759Z-orders-v1](changes/2026-11-02T1759Z-orders-v1.md): changed `orders.v1.OrdersService`. **Breaking.**
- [2026-11-02T1803Z-triggers-v1](changes/2026-11-02T1803Z-triggers-v1.md): changed `triggers.v1.TriggersService`.
- [2026-11-02T1812Z-orders-v1](changes/2026-11-02T1812Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-02T1921Z-orders-v1](changes/2026-11-02T1921Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-02T1922Z-orders-v1](changes/2026-11-02T1922Z-orders-v1.md): changed `orders.v1.OrdersReadService`, `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
- [2026-11-02T2243Z-marketdata-v1](changes/2026-11-02T2243Z-marketdata-v1.md): changed `marketdata.v1.MarketDataService`.
- [2026-11-02T2343Z-orders-v1](changes/2026-11-02T2343Z-orders-v1.md): changed `orders.v1.OrdersService`.
- [2026-11-02T2348Z-orderbook-v1](changes/2026-11-02T2348Z-orderbook-v1.md): changed `orderbook.v1.OrderbookService`.
- [2026-11-03T0123Z-triggers-v1](changes/2026-11-03T0123Z-triggers-v1.md): changed `triggers.v1.TriggersService`, `orders.v1.OrdersReadService`.
- [2026-11-03T0157Z-changelog-v1](changes/2026-11-03T0157Z-changelog-v1.md): added `changelog.v1.ChangelogService`.
- [2026-11-03T0308Z-orders-v1](changes/2026-11-03T0308Z-orders-v1.md): changed `orders.v1.OrdersReadService`.
- [2026-11-03T0320Z-orders-v1](changes/2026-11-03T0320Z-orders-v1.md): changed `orders.v1.OrdersService`, `triggers.v1.TriggersService`.
