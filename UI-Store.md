# UI — Store

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Store.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Store.luau)

Wires up the **Store** tab (`playerGui.NewUI.Frames.Store`).

## Layout (`PURCHASE_MAP`)

| Frame path | Type | Name |
| --- | --- | --- |
| `Main.ScrollingFrame.StarterPack` | gamepass | `Starter Pack` |
| `Main.ScrollingFrame.ExclusiveEgg` | product | `Exclusive Block` |
| `Main.ScrollingFrame.DoubleLuck` | product | `x2 Luck (15m)` |
| `Main.ScrollingFrame.EnchantSpeed` | product | `Super Speed` |
| `Main.ScrollingFrame.Passes1.AutoCollect` | gamepass | `Auto-Collect` |
| `Main.ScrollingFrame.Passes1.BlockSpeed` | product | `x2 Cash (15m)` |
| `Main.ScrollingFrame.Passes2.AutoCollect` | gamepass | `Lucky Clover` |
| `Main.ScrollingFrame.Passes2.BlockSpeed` | gamepass | `Magic Shield (Perm)` |
| `…` | … | … |

(See the source — table is loaded into a single dispatch loop.)

## Behaviour

* Buttons fire `Network.Purchases.promptGamepass`/`promptProduct` based on
  `PURCHASE_MAP[frame].type`.
* Visual effects (rotation, glow, sparkles) are applied per attribute as in
  the legacy ShopClient.
* `Top.Close` calls `InterfaceTabUtil.closeTab("Store")`.

## See also

* [Feature-Shops](Feature-Shops)
* [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses)
* [PurchaseHandler-Products](PurchaseHandler-Products)
