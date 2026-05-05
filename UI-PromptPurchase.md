# UI Overlay — Prompt Purchase

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Overlays/PromptPurchase.luau`](../src/ReplicatedStorage/Client/Interface/UI/Overlays/PromptPurchase.luau)

Custom in-game purchase prompt shown *before* the Roblox-native prompt for
high-friction products (e.g. high-tier steal). Lets the player confirm
intent first.

## Behaviour

* Listens on `Network.Purchases.ConfirmPrompt` (S→C with `{ productName }`).
* Shows price, description, [`Confirm`, `Cancel`] buttons.
* Confirm fires `Network.Purchases.promptProduct:FireServer(productName)`.
* Cancel sends `Network.Purchases.cancelPrompt`.

## Common pitfalls

* This overlay is **separate** from Roblox's native MarketplaceService
  prompt — both will appear in sequence.
