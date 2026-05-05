# DataComponent — DataPlots

**File:** [`src/ServerStorage/DataComponents/DataPlots.luau`](../src/ServerStorage/DataComponents/DataPlots.luau)

The largest and most central DataComponent in the game. Manages **plot
ownership, eggs (rolling, hatching, mutating), brainrots (placement, take,
steal), rebirth, plot spin, weather effects on plots**, and most of the
side-effects of dev-product purchases.

## Lifecycle (called by [DataHandler](Module-DataHandler))

* `playerAdded(player)` — Calls `AssignPlot(player)`. Subscribes to all
  `Network.Plots.*` events for this player. Hydrates the plot from
  `profileData.PlotData` (rebuilds slots, hatching eggs, mutating brainrots).
* `characterAdded(player, character)` — Re-runs spin enable, applies
  attributes (e.g. WalkSpeed under SuperSpeed boost), teleports to the plot
  Spawn if the character spawned at the Lobby.
* `playerRemoving(player)` — Snapshots running offline-cash accumulators back
  into `profileData.PlotData`, then calls `UnassignPlot(player)`.

## State

| Field | Shape | Notes |
| --- | --- | --- |
| `PlayerPlots` | `{ [Player] = Model }` | Bidirectional with `PlotStates` |
| `PlotModels` | `{ Model }` | **Free** plots (FIFO queue) |
| `PlotStates` | `{ [Model] = Player or nil }` | Reverse mapping |
| `AllPlots` | `{ Model }` | Free + occupied (stable order) |
| `CachedPlotsFloors` | `{ [Plot] = { Model } }` | Each Floor model on the plot |
| `CachedPlotsTextsUI` | `{ [Plot] = TextLabel }` | The "Owner: X" label |
| `CachedEggsFusionEffect` | `{ [Plot] = Folder }` | Detached on init, parented back during fusion |
| `SlotsTroves` | `{ [Slot] = Trove }` | Per-slot listeners (hatch timers, mutation pulses) |

## Public API (selected)

### Plot lifecycle

| Function | Purpose |
| --- | --- |
| `DataPlots.AssignPlot(player)` | Picks a free plot from the queue, marks it occupied, sets `ClientData.Plot`, expands floors based on `Rebirths` |
| `DataPlots.UnassignPlot(player)` | Resets the plot model, returns it to the queue |
| `DataPlots.GetPlayerPlot(player)` | Returns the assigned plot model |
| `DataPlots.TeleportPlayerToPlot(player, plot?)` | PivotTo `Floor1.Spawn` |
| `DataPlots.GetEmptyPlot()` / `GetAllPlots()` | Queue inspection |
| `DataPlots.ExpandPlotFloors(player)` | Rebuilds the visible floors when `Rebirths` changes |

### Spin (dropper button)

| Function | Purpose |
| --- | --- |
| `DataPlots.EnableSpin(player)` | (Re)enables the dropper button after cooldown |
| `DataPlots.UpdatePlayerSpinInfo(player)` | Pushes `PlotData.SpinInfo` to the atom |
| `DataPlots.EggRoll(player, isPaid)` | Performs a roll, picks eggs from `PlotUtil.EggsData`, mounts them on pillars |

Spin cadence is gated by:

* `GlobalSettings.SpinCooldown` — minimum delta between rolls.
* `GlobalSettings.BreakSpinEveryTry` — after N free spins the button "breaks"
  and `SpinInfo.IsBroken = true` for `BreakForSeconds`.
* `Network.Plots.BuyEggRoll` — Robux-funded paid roll (bypasses cooldown).

### Eggs

| Function | Purpose |
| --- | --- |
| `DataPlots.GiveEgg(player, eggName, source?)` | Adds an egg to `Backpack.Eggs` (capped by `BackpackEggsLimit`) |
| `DataPlots.GiveExclusiveEgg(player)` | Used by `ProductPurchaseHandlers["Exclusive Block"]` |
| `DataPlots.ConvertEggModelToRoll(...)` / `RemoveEggFromPillar(...)` | Pillar lifecycle |

### Hatching

| Network event | Server flow |
| --- | --- |
| `Network.Plots.PlaceAtSlot` (C→S) | Pulls egg from backpack, places on slot, starts hatch timer |
| `Network.Plots.HatchEgg` (C→S) | Manual finalisation (used by tutorial) |
| `Network.Plots.SkipEggHatch` (C→S) | Triggers `MarketplaceService:PromptProductPurchase` for the egg's Skip product (`SkipProductId` per egg) |
| `Network.Plots.EggHatchVFX` (S→C) | Plays the hatch VFX on the slot |

On hatch completion, `GiveBrainrot` is called (see below).

### Brainrots

| Function | Purpose |
| --- | --- |
| `DataPlots.GiveBrainrot(player, brainrotName, options?)` | Spawns a brainrot model on the next free slot |
| `DataPlots.GiveBrainrotByRarity(player, rarity)` | Picks a random brainrot from a rarity bucket — used by Group Reward, Wheel Spin, products |
| `DataPlots.HandleStealing(stealer, target, brainrotId)` | Moves a brainrot from target's slot to stealer's; honours Magic Shield + IsStealable + range checks |
| `DataPlots.TakeBrainrot(...)` | Consumes the brainrot (sells / moves to backpack) |

Stealing rules:

* Target must not have `Magic Shield` active (`PlayerAttributes.MagicShieldUntil`).
* The brainrot's `IsStealable = true`.
* Server-side proximity check (target's plot model + stealer's character).
* Cooldown via `PlayerCooldowns.Steal`.
* `GlobalSettings.HighTierMutationsAreOver` (=5) is the threshold for the
  "Steal High-Tier" product gate (which costs more Robux).

### Mutation

| Network event | Purpose |
| --- | --- |
| `Network.Plots.Mutate` (C→S) | Starts a mutation cycle on a slot's brainrot |
| `Network.Plots.RevealMutation` (S→C) | Triggers MutationReveal overlay |
| `Network.Plots.SkipMutation` (C→S) | Robux skip (per-tier from `Data.MutationSkipPricing`) |
| `Network.Plots.MutateFail` / `ClientMutateFail` (S→C) | UI fail state |
| `Network.Plots.KeepLostMutationSuccess` (S→C) | When `Keep Lost Mutation` product was used |

`KeepLostMutation(player, brainrotId)` is invoked by the corresponding
ProductPurchaseHandler when a mutation roll fails — the brainrot keeps its
previous tier instead of degrading.

### Rebirth

| Function | Purpose |
| --- | --- |
| `Network.Plots.Rebirth` (C→S) | Validates `Cash >= reqs[Rebirths+1].Cash`, applies `+1` to `Rebirths`, grants reward, calls `ExpandPlotFloors` |

Reward indices in `Data.Rebirths` map to:

| Index | Reward |
| --- | --- |
| 1 | Slots (extra slots per floor) |
| 2 | Offline (extra `OfflineEarningExtension`) |
| 3 | Luck (`+EggLuck`) |

### Weather

| Function | Purpose |
| --- | --- |
| `DataPlots.TriggerWeatherPlotsTrait(weatherName)` | Iterates every active plot and adds weather-derived traits to brainrots |

### Slot trove

`SlotsTroves[slot]` holds per-slot timers (hatch ticker, mutation pulse,
offline-cash accumulator). It is destroyed on take/steal/leave.

## Side effects

* Reads / writes `profileData.PlotData`, `Backpack`, `EggsReceived`,
  `EggsPlaced`, `EggsHatched`, `Mutations`, `Rebirths`, `OfflineEarningExtension`,
  `EggLuck`, `Index`, `Cash`.
* Listens to almost the entire `Network.Plots` namespace.
* Calls `DataIndex.AddBrainrotToIndex` on every hatch.
* Calls `DataCash.giveCash`/`reduceCash` for every cash-affecting action.
* Mutates `workspace.Bases.<plot>` directly (slot models, dropper, pillars).

## Common pitfalls

* `PlotsInitialized` is set after the cache loop completes. Calls before
  that flag (early `playerAdded`, `Network.Plots.*` race conditions) yield
  with a warning — keep new code paths inside `task.spawn` blocks.
* Adding a new slot/brainrot field requires updating both `PlotData` types in
  `Shared.Types.luau` and any `Reconcile` calls used here.
* Touching `workspace.Bases.<plot>` from another script is unsafe — every
  manipulation of plot models should go through `DataPlots`.
