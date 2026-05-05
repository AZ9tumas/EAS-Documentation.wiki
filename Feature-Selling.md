# Feature — Selling

The seller area is at `workspace.Shops.Sell.SellerArea`. Selling does not use
a tab — it uses a per-player BillboardGui (the **SellerBillboard**) that
spawns when the player approaches.

## Flow

1. The player walks near the seller.
2. The client opens [Component-SellerBillboard](Component-SellerBillboard)
   (a `BillboardGui` cloned from `ServerStorage.SellerBillboard`).
3. Five buttons are exposed: `SellBrainrots`, `SellEggs`, `SellHandItem`,
   `CheckValue`, `Close`.
4. Each sell button invokes a RemoteFunction under `Network.Seller`. The
   server computes the value, pays via `DataCash.giveCash`, and removes the
   sold items.
5. The billboard auto-destroys when the player is more than 15 studs away.

## Pricing

Sell price = `floor(BaseCPS * accumulatedSeconds * (SellerPricePercentage/100))`
where `SellerPricePercentage` defaults to 50. Source:
[`GlobalSettings.SellerPricePercentage`](Module-GlobalSettings).

## UI access points

* **Seller HUD button** ([UI-Seller](UI-Seller)) teleports the player to
  `SellerArea` and re-frames the camera.
* **CheckValue** is a read-only preview that returns the prospective sell
  total without mutating anything.

## See also

* [Component-SellerBillboard](Component-SellerBillboard)
* [Module-Network](Module-Network) — `Network.Seller.*`
