# UI — HUD Starter Pack

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/StarterPack.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/StarterPack.luau)

Pulsing button that prompts purchase of the **Starter Pack** gamepass.
Hidden once the player owns it.

## Behaviour

* Subscribes to [`ClientData.OwnedGamepasses`](Module-ClientData).
* Visible when `OwnedGamepasses["Starter Pack"]` is falsy.
* On click, fires `Network.Purchases.promptGamepass:FireServer("Starter Pack")`.
* Plays a continuous size-pulse tween while visible.

## See also

* [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses)
