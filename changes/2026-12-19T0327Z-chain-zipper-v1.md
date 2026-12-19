---
services:
  - chain.zipper.v1.ZipperService
  - chain.analytics.v1.ChainAnalyticsService
kind: added
breaking: false
wire_compatible: true
---

## What and why

`AssetChainVariant` gains `group_id` (field 17, `string`): the zipped asset group of the route. It is the `group_id` that `ChainAnalyticsService.GetZippedAssetSupplyGroup` requires. Until now no public read returned a valid group ID, so a client could not call the group supply read without guessing.

- Every route listed by `GetDepositWithdrawConfig` carries a non-empty `group_id`, and each listed `group_id` is accepted by `GetZippedAssetSupplyGroup`.
- Several routes can share one group. The group supply read returns one series for each enabled route in the group that belongs to a Polyester asset, the same routes the config lists.
- A group ID can change when asset listings change. Read it from the config response each time instead of hard-coding or storing it.

`GetZippedAssetSupplyGroupRequest.group_id` and `GetZippedAssetSupplyGroupResponse.group_id` now document where the value comes from. The request's `group_id` now accepts up to 128 characters (was 64), so every listed group ID passes validation. This only loosens the bound: requests valid before stay valid.

## How clients use it

Load the config, pick a variant, and pass its `group_id` to the group supply read:

```json
POST /chain.zipper.v1.ZipperService/GetDepositWithdrawConfig
{}
```

```json
POST /chain.analytics.v1.ChainAnalyticsService/GetZippedAssetSupplyGroup
{"groupId": "<variants[].groupId from the config>", "range": "DAY_1"}
```

REST: `GET /v1/chain/deposit-withdraw/config` returns it as `assets[].variants[].groupId`, always present. Pass it as `groupId` to `GET /v1/chain/analytics/zipped-asset-supply/group`.

## Migration

None: the field is new, the wire and JSON shapes are otherwise unchanged, and the longer `group_id` bound accepts every request accepted before.
