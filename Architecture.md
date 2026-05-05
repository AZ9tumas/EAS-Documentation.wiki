# Architecture Overview

## Framework

Eat An Steal does **not** use Knit. It uses a small custom loader pattern:

```lua
local modules = script.Parent.Services:GetChildren()
for _, module in ipairs(modules) do loadModule(module, "init") end
for _, module in ipairs(modules) do loadModule(module, "onStart") end
```

This is repeated in three places:

| Loader | Location | What it loads |
| --- | --- | --- |
| Server runtime | `ServerScriptService/Server/Runtime.server.luau` | `ServerScriptService.Server.Services.*` |
| Client runtime | `StarterPlayerScripts/Client/Runtime.client.luau` | `Client/Controllers/*` (then waits for `ProfileLoaded` attribute) |
| GameService / GameController | `Server/Services/GameService` and `Client/Controllers/GameController` | Tag-driven `ServerStorage.Components` / `ReplicatedStorage.Client.Components`, plus any `init`-bearing module under `ServerStorage.Main` / `Client.Main` / `Client.Misc` / `Client.Character` |

Folder layout:

```
src/
├── ServerScriptService/
│   ├── Server/
│   │   ├── Runtime.server.luau    ← server entry point
│   │   └── Services/
│   │       └── GameService.luau   ← post-Runtime component loader
│   ├── Service/
│   │   └── AnalyticsService.luau  ← single global Analytics util
│   ├── PlayerData/                ← PlayerDataStore (Ranu) module
│   ├── Admin/                     ← Cmdr admin commands
│   └── General/                   ← FriendsInServer, Weather loop, Conveyors
├── ServerStorage/
│   ├── DataHandler.luau           ← per-player profile facade
│   ├── DataComponents/            ← per-key data handlers (DataCash, DataPlots, …)
│   ├── PurchaseHandlers/          ← gamepass / dev-product grant tables
│   ├── Modules/                   ← PlayerAttributes, PlayerCooldowns, Weather, Analytics
│   ├── Main/                      ← non-tag init modules (ServerStateSyncer, ProximityPrompts)
│   ├── Info/                      ← server-only static info (Codes)
│   ├── Base/Floor1/Dropper/       ← prefab dropper used by every plot
│   ├── BrainrotPack/              ← packaged starter brainrots
│   └── SellerBillboard/           ← BillboardGui handler shipped to PlayerGui at runtime
├── StarterPlayer/
│   ├── StarterPlayerScripts/
│   │   ├── Client/
│   │   │   ├── Runtime.client.luau ← client entry point
│   │   │   └── Controllers/        ← GameController, UIController
│   │   ├── LoadCmdrClient.client.luau
│   │   └── Misc/                   ← AutoScaleUIStroke, CameraShake, ScreenShake
│   └── StarterCharacterScripts/
└── ReplicatedStorage/
    ├── Network.luau                ← typed RemoteEvent registry
    ├── GlobalSettings.luau         ← gameplay constants (cooldowns, durations)
    ├── Packages/                   ← Charm, CharmSync, Signal, Trove, Promise, Loader, TableUtil
    ├── Client/
    │   ├── ClientData/             ← Charm atom registry mirrored from profile
    │   ├── Main/                   ← ClientDataSyncer, ClientStateSyncer
    │   ├── Components/             ← tag-driven CollectionService modules
    │   ├── Misc/                   ← ChatMessages, Music
    │   ├── Character/              ← character-bound modules
    │   └── Interface/              ← UI Components + UI/Tabs/HUD/Overlays/World
    ├── Data/                       ← static config (Eggs, Brainrots, Rebirths, Wheel, Pity, Events, Codes-via-server, …)
    ├── Shared/
    │   ├── Types.luau              ← all profile-shape types
    │   ├── Constants.luau          ← (mostly empty placeholder)
    │   ├── SyncedState.luau        ← server→client synced atoms (leaderboards, weather)
    │   ├── Game/                   ← PlotUtil, ItemUtil, LootUtil
    │   ├── Info/                   ← Settings, Gamepasses, Products, Keybinds, Ranks, Badges
    │   ├── Modules/                ← Cooldown, SyncedTime, WaveTransition, spr
    │   ├── Classes/                ← Trove, ripple, Octree, Zone, CameraShaker, TypedRemote
    │   └── Utility/                ← format/string/table/time/observers helpers
    ├── Assets/                     ← models, GUIs, sounds, effects (PlayerGui copy lives under Assets.Interface.PlayerGui)
    ├── BaseSamples/Floor1/Dropper/ ← prefab dropper imported into each plot
    ├── Helper Modules/             ← UITweening, RichText, BackpackUIToggle
    ├── Libraries/                  ← Rng module
    └── Satchel / TopbarPlus / Auras
```

## Data flow

1. Player joins → `LoadPlayerDatastoreDataWithoutModule.server.luau` /
   `PlayerDataStore` session-locks and loads the profile, sets the
   `ProfileLoaded` attribute, and calls
   `DataHandler.playerAdded(player, profileData)`.
2. `DataHandler.playerAdded`:
   * Deep-copies the empty `ClientData` atom registry per-player.
   * Hydrates each atom from `profileData[key]` (warning if missing and not in `IgnoreDataStoreCheck`).
   * Spins up a `CharmSync.server` that fires `Network.ClientData.Sync` to
     the player whenever any atom is written.
   * Iterates every module under `ServerStorage.DataComponents` (sorted by
     `LoadOrder` attribute), calling `playerAdded`.
3. The client `ClientDataSyncer` connects `Network.ClientData.Sync` →
   `CharmSync.client:sync(payload)` and sets `ClientDataLoaded` on the player
   the first time a payload arrives.
4. UI modules subscribe to atoms via `Charm.subscribe(ClientData.Cash, …)`
   and re-render reactively. There is no Knit-style request/response — UI
   reads always come from the local atom mirror.

## Mutation contract

The canonical write looks like:

```lua
local profileData, clientData = DataHandler.getProfileData(player)
if not profileData or not clientData then return end

profileData.Cash += 100             -- 1. write the truth
clientData.Cash(profileData.Cash)   -- 2. push the new value into the atom
```

Step 2 is **not** automatic. Forgetting it desyncs the UI until the next
write that *does* push. Components that mutate nested tables (e.g.
`PlotData`) use `clientData.PlotData(deepCopy(profileData.PlotData))` so the
atom sees an actual change.

## Critical loops

### Plot loop

```
Player joins → DataPlots.AssignPlot
                    │
                    ▼
        Floor1 cloned in for every owned floor
                    │
                    ▼
        Dropper attached, Spin button enabled
                    │
                    ▼
        Player presses Spin → EggRoll  → eggs land on pillars
                    │
                    ▼
        Player picks egg → PlaceAtSlot → slot starts hatching
                    │
                    ▼
        HatchEgg → Brainrot model spawns on slot,
                   Index updated, OfflineCash starts accumulating
                    │
                    ▼
        Brainrot is mutatable → Mutate / SkipMutation / RevealMutation
                    │
                    ▼
        Other players → StealBrainrot (gated by Magic Shield, traits)
```

See [Feature-Plots](Feature-Plots) and
[DataComponent-DataPlots](DataComponent-DataPlots) for the exhaustive
remote/server-method list. There is **one** Roblox model per `workspace.Bases`
slot — `DataPlots` holds the runtime mapping and reuses the same model when a
player leaves and another joins.

### Cash / Candy loop

* All cash mutations go through `DataCash.giveCash` / `reduceCash` /
  `setCash`. `giveCash` multiplies by `getCashMultiplier(player)` unless
  `not_affected_by_multiplier` is true.
* `getCashMultiplier` adds:
  * `+0.1 × FriendsInServer` attribute
  * `+0.5` if `VIP Status` gamepass
  * `+2` if `x2Cash` attribute is set (from product)
  * Multiplied by `GlobalSettings.IndexReaderMultiplier` (×2) if `Index Reader` gamepass

### Weather / event loop

* `ServerScriptService.General.Weather.server.luau` shuffles
  `Data.Events.Events` and starts a new weather every `Frequency` seconds.
* `ServerStorage.Modules.Weather` is the class — only one instance per name,
  auto-cleans after `Data.Events.Duration`. Active weathers are mirrored to
  clients via `SyncedState.WeatherEvents`.
* Periodically (`TRIGGER_CHECK_INTERVAL = 60s`) it calls
  `DataPlots.TriggerWeatherPlotsTrait(name)` which adds traits to brainrots.

## Configuration sources of truth

| File | Owns |
| --- | --- |
| `ReplicatedStorage.GlobalSettings` | Spin cooldowns, backpack limits, boost durations, server-luck multipliers, offline-earning duration |
| `ReplicatedStorage.Data.Eggs.*` | Per-egg DisplayName, Rarity, HatchTime, Weight, Price, SkipProductId, item pool |
| `ReplicatedStorage.Data.Brainrots` | Per-brainrot DisplayName, Rarity, BaseCPS, Weight |
| `ReplicatedStorage.Data.Rebirths` | Rebirth tier requirements + rewards |
| `ReplicatedStorage.Data.Pity` | Pity-roll thresholds per rarity |
| `ReplicatedStorage.Data.Wheel` | Spin-wheel slot rewards & weights |
| `ReplicatedStorage.Data.Events` | Weather definitions (`OnActivation`/`OnDeactivation`/`Rarity`) |
| `ReplicatedStorage.Data.MutationTier` / `EggsMutation` / `MutationsInfo` / `MutationSkipPricing` | Mutation tiers, per-egg mutation chances, skip product IDs |
| `ReplicatedStorage.Shared.Info.Gamepasses` | Asset IDs per gamepass name |
| `ReplicatedStorage.Shared.Info.Products` | Asset IDs per developer product name |
| `ReplicatedStorage.Shared.Info.Settings` | Setting names + types (Toggle / Numbers) |
| `ReplicatedStorage.Shared.Info.Badges` | Badge IDs per name |
| `ServerStorage.Info.Codes` | Redeemable code -> reward map (server-only) |
| `ServerScriptService.PlayerData.PlayerDataStore.DefaultData` | Profile template (the canonical schema) |

## Anti-cheat / validation principles

* All currency / inventory / plot mutations are server-side and gated through
  `DataHandler.getProfileData`. Clients never write to atoms directly.
* `RatelimitUtil` (`ReplicatedStorage.Shared.Utility.RatelimitUtil`) is used
  on `Network.Plots.*` events that fire on button-mash (e.g. EggRoll,
  PlaceAtSlot) — `PlotUtil.ButtonRatelimit` defaults to 100ms.
* Stealing range and validity is server-validated in
  `DataPlots.HandleStealing` — clients merely send the source/target/index.
* DevProduct receipts are deduplicated via `DataHandler.purchaseIdCheckAsync`
  (`PurchaseIdCache` in profile, capped at 100).
* `Network.Settings.ClientUpdateSettings` is rate-limited per-update count
  inside `DataSettings.updateSettings`.
* All `Trade*` flow validates ownership server-side and uses 30s pending-request timeouts.
