# UI — Seller (button)

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Seller.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Seller.luau)

The "Go to seller" HUD button. Teleports the player to
`workspace.Shops.Sell.SellerArea` with a camera tween.

## Behaviour

Same pattern as [UI-Plot](UI-Plot). After the teleport, the world's
[Component-SellerBillboard](Component-SellerBillboard) takes over and shows
the actual sell UI.
