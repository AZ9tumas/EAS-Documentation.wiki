# Module — DefaultData (profile template)

**File:** [`src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau)

This table defines the canonical shape of a player profile. It is reconciled
into every loaded profile (missing keys are filled in with defaults). The
matching client-side mirror is in
[`ReplicatedStorage.Client.ClientData/init.luau`](Module-ClientData) — every
top-level key here should have an atom there (or be listed in
`IgnoreDataStoreCheck`).

## Schema

| Key | Default | Type / shape | Owned by |
| --- | --- | --- | --- |
| `JoinedSessionAt` | `0` | UTC timestamp | [DataStats](DataComponent-DataStats) |
| `LeftSessionAt` | `0` | UTC timestamp | DataStats |
| `Playtime` | `0` | Seconds (incremented while spawned) | DataStats |
| `FirstTimePlayed` | `0` | UTC of first ever join (analytics) | DataStats |
| `RobuxSpent` | `0` | Sum of all PriceInRobux values granted | [DataDeveloperProducts](DataComponent-DataDeveloperProducts) |
| `Donated` | `0` | Robux donated via Gifting | [DataGifting](DataComponent-DataGifting) |
| `Cash` | `1000` | Primary currency | [DataCash](DataComponent-DataCash) |
| `Candy` | `0` | Secondary currency (event drops) | [DataCandy](DataComponent-DataCandy) |
| `Mutations` | `0` | Total number of mutation events | [DataPlots](DataComponent-DataPlots) |
| `Rebirths` | `0` | Rebirth tier | DataPlots |
| `OfflineEarningExtension` | `0` | Extra seconds added to offline cap | DataPlots / Rebirth |
| `CashMulti` | `1` | Persistent cash multiplier from rebirth perks | DataCash |
| `EggLuck` | `1` | Persistent luck multiplier | DataPlots |
| `HasCompletedTutorial` | `false` | Boolean | Tutorial UI |
| `TutorialStep` | `1` | Integer | Tutorial UI |
| `EggsReceived` / `EggsPlaced` / `EggsHatched` | `0` | Lifetime counters | DataPlots |
| `LastDailyRewardTime` | `0` | UTC | [DataComponent-DataComponents](Feature-DailyRewards) |
| `PlotData` | `{ Floors = {}, SpinInfo = {…}, RollsInfo = {…} }` | See `Shared.Types.PlotData` | DataPlots |
| `Index` | `{}` | `{ [tier] = { [brainrotName] = true } }` | [DataIndex](DataComponent-DataIndex) |
| `Traits` | `{}` | Active server-luck / event traits | DataPlots |
| `Backpack` | `{ Eggs = {}, Brainrots = {} }` | See `Shared.Types.Backpack` | [DataBackpack](DataComponent-DataBackpack) |
| `GroupRewardClaimTime` | `0` | UTC, last group reward claim | [DataGroupRewards](DataComponent-DataGroupRewards) |
| `Spins` | `0` | Wheel spins owned | [DataSpin](DataComponent-DataSpin) |
| `NextSpinAt` | `0` | UTC, when next free wheel spin unlocks | DataSpin |
| `Gamepasses` | `{}` | `{ [gamepassName] = true }` | [DataGamepasses](DataComponent-DataGamepasses) |
| `Settings` | (default user settings) | See `Shared.Info.Settings` | [DataSettings](DataComponent-DataSettings) |
| `Badges` | `{}` | `{ [badgeName] = true }` | DataHandler |
| `RedeemedCodes` | `{}` | `{ [codeName] = true }` | [DataCodes](DataComponent-DataCodes) |
| `PurchaseIdCache` | `{}` | Receipt-id ring buffer (max 100) | DataHandler |
| `__meta` | `{ version = …, … }` | PlayerDataStore internal | PlayerDataStore |

## Adding a new key

1. Add the key + sensible default to `DefaultData.luau`.
2. Add a matching atom to `ReplicatedStorage.Client.ClientData/init.luau`,
   or list the key in `IgnoreDataStoreCheck` if it's server-only.
3. Add a DataComponent (or extend one) under `ServerStorage.DataComponents`.
4. Update [`Shared.Types.luau`](Module-Types) if the value is structured.
5. Wire client subscriptions where needed.

## Common pitfalls

* Defaults must be JSON-safe (no `Vector3`, no `Instance`). The Plot model is
  *not* persisted — it's set on the atom from the live workspace each session.
* `__meta` is owned by PlayerDataStore — never touch it directly.
* Numerical defaults like `Cash = 1000` are also *first-join grants*. There
  is no separate "starter pack" — it just *is* the default.
