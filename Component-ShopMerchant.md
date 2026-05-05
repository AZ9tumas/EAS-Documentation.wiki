# Component — ShopMerchant (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/ShopMerchant.luau`](../src/ReplicatedStorage/Client/Components/ShopMerchant.luau)

CollectionService tag handler for the world-side "Shop" NPC.
Tag = `ShopMerchant`.

## Behaviour

* `tagAdded(model)` — finds the `ProximityPrompt` (or Hitbox part) on the
  model and connects `PromptTriggered`/`Touched` to call:
  ```lua
  InterfaceTabUtil.openTab("Shop")  -- redirected to NewUI.Frames.Store
  ```
  The redirect happens inside [InterfaceTabUtil](Module-InterfaceTabUtil) via
  `TAB_REDIRECTS["Shop"] = "Store"`.
* `tagRemoved(model)` — disposes Trove.

## See also

* [UI-Store](UI-Store) — the Store tab itself.
