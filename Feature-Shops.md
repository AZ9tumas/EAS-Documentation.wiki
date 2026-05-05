# Feature — Shops

The "Store" tab is the main shop. There is also an in-world `ShopMerchant`
NPC tag which simply opens the same tab.

## Store layout (`playerGui.NewUI.Frames.Store`)

* `Top` — header with a `Close` button.
* `Main.ScrollingFrame` — contains:
  * `StarterPack` — gamepass: **Starter Pack**.
  * `ExclusiveEgg` — product: **Exclusive Block**.
  * `DoubleLuck` — product: **x2 Luck (15m)**.
  * `EnchantSpeed` — product: **Super Speed**.
  * `Passes1.AutoCollect` — gamepass: **Auto-Collect**.
  * `Passes1.BlockSpeed` — product: **x2 Cash (15m)**.
  * `Passes2.AutoCollect` — gamepass: **Lucky Clover** *(label inherited)*.
  * (etc — see `PURCHASE_MAP` in [`Tabs/Store.luau`](UI-Store))

## Visual effects

The Store inherits the visual style of the legacy `ShopClient_EAS` script:

* `IsRay` attribute → 360° rotation animation (15 s linear, infinite).
* `ShineGlow` UIGradients pulse from offset `(-1,0)` to `(1,0)` every 1.5 s.
* Frames with `SparkleEmitter = true` spawn fading sparkle ImageLabels
  every 0.5 s.

## Purchase routing

Each button press resolves through `PURCHASE_MAP[Section/SubItem]` to a
`{ type = "gamepass"|"product", name = "<Display Name>" }` and fires
`Network.Purchases.promptGamepass` or `promptProduct`.

## See also

* [UI-Store](UI-Store) — the client script.
* [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses)
* [PurchaseHandler-Products](PurchaseHandler-Products)
