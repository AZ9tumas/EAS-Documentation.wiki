# Component — SellMerchant (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/SellMerchant.luau`](../src/ReplicatedStorage/Client/Components/SellMerchant.luau)

CollectionService tag handler for the world-side "Sell" NPC. Tag = `SellMerchant`.

## Behaviour

Currently a placeholder — `tagAdded` connects a ProximityPrompt or `Touched`
event but the open-tab call is **disabled**. The seller flow uses the
[Component-SellerBillboard](Component-SellerBillboard) instead, which spawns
a per-player BillboardGui near the merchant.

## Reactivating

If you want a tab-style sell UI, uncomment the `InterfaceTabUtil.openTab("Sell")`
line and create a matching `Sell` frame under `playerGui.Tabs` (or NewUI).
