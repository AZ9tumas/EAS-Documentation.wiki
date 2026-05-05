# DataComponent — DataGamepasses

**File:** [`src/ServerStorage/DataComponents/DataGamepasses.luau`](../src/ServerStorage/DataComponents/DataGamepasses.luau)

Owns the `Gamepasses` profile key (`{ [name] = true }`) and is the
**dispatcher** for every gamepass purchase / re-grant. Wires
`MarketplaceService.PromptGamePassPurchaseFinished` and walks
`MarketplaceService:GetGamePassesAsync` to detect already-owned passes.

## Public API

| Function | Purpose |
| --- | --- |
| `DataGamepasses.checkForOwnedGamepasses(player)` | Iterates `Shared.Info.Gamepasses` and verifies ownership via `MarketplaceService:UserOwnsGamePassAsync`. For each newly-owned pass, calls `doGamepassStuff`. Run on `ClientSignaledLoaded`. |
| `DataGamepasses.doGamepassStuff(player, gamepassName)` | The single grant path. Looks up `PurchaseHandlers.GamepassPurchaseHandlers[name]` and runs it. Updates `profileData.Gamepasses[name] = true`. |
| `DataGamepasses.OnGamepassUpdated` | `Signal<player, gamepassName>` fired after every successful grant — used by HUD UIs to refresh boost icons. |

## Lifecycle

* `playerAdded` connects `MarketplaceService.PromptGamePassPurchaseFinished`
  for the player.
* When `ClientSignaledLoaded` becomes truthy, `checkForOwnedGamepasses` runs
  asynchronously to grant any pass purchased while offline.

## See also

* [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses) — the actual grant logic per gamepass.
* [`Shared.Info.Gamepasses`](Module-GlobalSettings) — name → asset ID mapping.

## Common pitfalls

* `doGamepassStuff` is invoked **once per session** for already-owned passes
  (re-grants every join). Handlers must be idempotent.
* `MarketplaceService:UserOwnsGamePassAsync` rate-limits aggressively. The
  walk uses `pcall` and silently skips errors — re-running the check too
  often will throttle.
