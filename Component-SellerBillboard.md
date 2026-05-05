# Component — SellerBillboard (UIHandler)

**Files:**
* [`src/ServerStorage/SellerBillboard/UIHandler.client.luau`](../src/ServerStorage/SellerBillboard/UIHandler.client.luau) — runs on the client (LocalScript shipped via `Assets.Interface.PlayerGui` migration).
* [`src/ServerStorage/SellerBillboard/`](../src/ServerStorage/SellerBillboard/) — the BillboardGui template.

The **selling UI** in this game is *not* a tab. It's a 5-button
BillboardGui that spawns near the seller area when the player walks within
range.

## Buttons

| Button | Effect |
| --- | --- |
| `SellBrainrots` | `Network.Seller.SellBrainrots:InvokeServer()` — sells everything in `Backpack.Brainrots` |
| `SellEggs` | `Network.Seller.SellEggs:InvokeServer()` |
| `SellHandItem` | `Network.Seller.SellHandItem:InvokeServer()` |
| `CheckValue` | `Network.Seller.CheckValue:InvokeServer()` — read-only preview |
| `Close` | Hides the billboard locally |

All four sell calls return the cash awarded — the UI displays a notification
on success.

## Auto-cull

The script polls the player's distance to the seller part. Once the
character is more than `15 studs` from the seller, the billboard is
destroyed (re-spawned on next approach).

## Pricing

Sell value uses [`GlobalSettings.SellerPricePercentage`](Module-GlobalSettings)
(50%) of the brainrot's accumulated cps × time. Server-side computation lives
in `DataPlots` (the server is the only authority).

## See also

* [Feature-Selling](Feature-Selling) for the full flow.
