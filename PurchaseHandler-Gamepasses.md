# Purchase Handlers — Gamepasses

**File:** [`src/ServerStorage/PurchaseHandlers/GamepassPurchaseHandlers.luau`](../src/ServerStorage/PurchaseHandlers/GamepassPurchaseHandlers.luau)

Per-gamepass grant logic. Looked up by name from
[DataGamepasses.doGamepassStuff](DataComponent-DataGamepasses).

| Gamepass | ID | Behaviour |
| --- | --- | --- |
| `Auto-Collect` | `1674209886` | Marker only — auto-claim is read by `DataPlots` and applies on every accumulator tick |
| `Magic Shield (Perm)` | `1674301793` | Sets `PlayerAttributes.MagicShieldPerm = true`. `DataPlots.HandleStealing` rejects when this is set or when temp shield is active |
| `Index Reader` | `1683271610` | Marker — `DataCash.getCashMultiplier` multiplies the entire result by `GlobalSettings.IndexReaderMultiplier` (×2) |
| `Starter Pack` | `1676865684` | One-time grant on first purchase: `Brr Brr Patapim` brainrot at tier 5, `Bombardino Crocodilo` at tier 6, an `Arcane Block` egg, and 100 000 cash |
| `VIP Status` | `1674447450` | Marker — adds `+0.5` to the cash multiplier |
| `Triple Hatch` | `1674161903` | TODO — currently a stub; intended to grant 3 brainrots per hatch |
| `Unbreakable Button` | `1673944119` | Marker — `DataPlots.EnableSpin` skips the `BreakSpinEveryTry` break |
| `Lucky Clover` | `1674560397` | Marker — `PlotUtil.GetExtraLuckMulti` adds a constant luck bonus |

All handlers are **idempotent**: they run on every join (via
`checkForOwnedGamepasses`) and on the actual purchase event.

## Adding a new gamepass

1. Add `[Name] = AssetId` to [`Shared.Info.Gamepasses`](Module-GlobalSettings).
2. Add a handler `[Name] = function(player, profileData, clientData) … end`
   here.
3. If the pass is a marker only (e.g. multiplier), wire the read in the
   relevant DataComponent / Module.
