# Eat An Steal — Developer Wiki

Welcome to the **Eat An Steal** developer wiki. This wiki is the canonical
reference for every crucial server-side and client-side module that powers the
game. It is intended for engineers maintaining or extending the codebase.

> **Eat An Steal** is a Roblox plot-tycoon / brainrot collector / stealing game.
> Each player owns a plot with floors of slots; they roll eggs, hatch them into
> brainrots, mutate them through tiers, collect cash, and (optionally) steal
> brainrots from other players.

The runtime is built on a custom lightweight loader (no Knit), with
[ProfileStore]-style persistence via the open-source **PlayerDataStore** module
and reactive client/server state syncing through **Charm** atoms.

[ProfileStore]: https://devforum.roblox.com/t/playerdatastore/3926077

---

## How the wiki is organised

GitHub wikis are flat, so pages are prefixed by category:

| Prefix | Meaning |
| --- | --- |
| `Architecture` | High-level overview of how the systems interact |
| `Bootstrap-…` | Entry-point scripts and their loaders |
| `Module-…` | Long-lived shared modules (Network, ClientData, PlotUtil, …) |
| `Service-…` | Server-side service modules under `ServerScriptService.Server.Services` and `ServerScriptService.Service` |
| `DataComponent-…` | Server-side per-data-key handlers under `ServerStorage.DataComponents` |
| `Controller-…` | Client-side controller modules under `StarterPlayerScripts.Client.Controllers` |
| `Component-…` | Tag-driven server/client components under `ServerStorage.Main` / `ReplicatedStorage.Client.Components` |
| `UI-…` | Per-UI-screen client modules under `ReplicatedStorage.Client.Interface.UI` |
| `Feature-…` | End-to-end feature pages that span multiple files (Plots, Shops, Stealing, Weather, …) |
| `PurchaseHandler-…` | Gamepass / DevProduct grant handlers |

Use the **[Sidebar](_Sidebar)** for quick navigation.

---

## Architectural primer

```
                 ┌────────────────────────────────────────────┐
                 │       Roblox DataStore (per-player)        │
                 └────────────────────┬───────────────────────┘
                                      │
                  ┌───────────────────▼────────────────────┐
                  │        PlayerDataStore (Ranu)          │  ← session-locked
                  │        ServerScriptService.PlayerData  │     persistence
                  └───────────────────┬────────────────────┘
                                      │  GetData / SetValue
                  ┌───────────────────▼────────────────────┐
                  │         DataHandler (ServerStorage)     │ ← single facade
                  └───────────────────┬────────────────────┘
                                      │  getProfileData(player) -> (profile, atoms)
   ┌──────────────────────────────────┼──────────────────────────────────────┐
   │   Server-side DataComponents (one per top-level profile key)            │
   │                                                                          │
   │   DataCash, DataCandy, DataPlots, DataBackpack, DataIndex, DataStats,    │
   │   DataGamepasses, DataDeveloperProducts, DataTrading, DataLeaderboards,  │
   │   DataCodes, DataGifting, DataGroupRewards, DataSettings, DataSpin,      │
   │   DataPrompts, DataItems, DataCharacters                                 │
   └───────────────────────────────────┬──────────────────────────────────────┘
                                       │  Charm atoms (syncer)
                  ┌────────────────────▼────────────────────┐
                  │     ReplicatedStorage.Client.ClientData  │ ← reactive state
                  └────────────────────┬────────────────────┘
                                       │  Charm.subscribe(...)
                  ┌────────────────────▼────────────────────┐
                  │   Client UI / Components / Controllers   │
                  └──────────────────────────────────────────┘
```

* **Server is authoritative** for every currency, every roll, every steal, and every mutation.
* **Charm atoms** mirror a subset of profile data to the client; they are the only "live" data the UI reads.
* **`Network.luau`** is the typed RemoteEvent / RemoteFunction registry — there is no manual `Instance.new("RemoteEvent")` anywhere in the codebase.
* **Plot ownership** is a server-side bidirectional map (`PlayerPlots`/`PlotStates`) inside `DataPlots`. Each `workspace.Bases.Base*` model is a free plot until claimed.

For a deeper system map, see **[Architecture](Architecture)**.

---

## Top-level entry points

| Script | Side | Purpose |
| --- | --- | --- |
| [Bootstrap-Server-Runtime](Bootstrap-Server-Runtime) | Server | Iterates `Service.*` modules and calls `init` then `onStart` |
| [Bootstrap-PlayerData](Bootstrap-PlayerData) | Server | Initializes PlayerDataStore + DataHandler + per-player lifecycle |
| [Bootstrap-GameService](Bootstrap-GameService) | Server | Loads `ServerStorage.Main` modules and tag-driven `ServerStorage.Components` |
| [Bootstrap-Client-Runtime](Bootstrap-Client-Runtime) | Client | Waits for `ProfileLoaded`, calls `init`/`onStart` on `Controllers/*` |
| [Bootstrap-GameController](Bootstrap-GameController) | Client | Loads `Client/Main`, `Client/Components` (tag-driven), `Client/Misc`, `Client/Character` |
| [Bootstrap-UIController](Bootstrap-UIController) | Client | Migrates UI assets to `PlayerGui`, loads `Client/Interface` modules |

---

## Quick links

* **Persistence:** [Module-PlayerDataStore](Module-PlayerDataStore) · [Module-DataHandler](Module-DataHandler) · [Module-DefaultData](Module-DefaultData)
* **Networking:** [Module-Network](Module-Network) · [Module-ClientData](Module-ClientData) · [Module-SyncedState](Module-SyncedState)
* **Plot tycoon loop:** [Feature-Plots](Feature-Plots) · [DataComponent-DataPlots](DataComponent-DataPlots) · [Module-PlotUtil](Module-PlotUtil) · [UI-Plot](UI-Plot)
* **Eggs / Brainrots / Mutations:** [Feature-EggsAndBrainrots](Feature-EggsAndBrainrots) · [Feature-Mutations](Feature-Mutations) · [DataComponent-DataBackpack](DataComponent-DataBackpack) · [DataComponent-DataIndex](DataComponent-DataIndex)
* **Currency:** [DataComponent-DataCash](DataComponent-DataCash) · [DataComponent-DataCandy](DataComponent-DataCandy)
* **Stealing & PvP:** [Feature-Stealing](Feature-Stealing)
* **Monetization:** [DataComponent-DataGamepasses](DataComponent-DataGamepasses) · [DataComponent-DataDeveloperProducts](DataComponent-DataDeveloperProducts) · [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses) · [PurchaseHandler-Products](PurchaseHandler-Products) · [DataComponent-DataGifting](DataComponent-DataGifting)
* **Social:** [DataComponent-DataTrading](DataComponent-DataTrading) · [DataComponent-DataLeaderboards](DataComponent-DataLeaderboards) · [DataComponent-DataGroupRewards](DataComponent-DataGroupRewards) · [DataComponent-DataCodes](DataComponent-DataCodes)
* **Wheel / Spin:** [DataComponent-DataSpin](DataComponent-DataSpin) · [UI-WheelSpin](UI-WheelSpin)
* **Daily / Spinning:** [Feature-DailyRewards](Feature-DailyRewards) · [Feature-PlotSpin](Feature-PlotSpin)
* **Weather / Events:** [Feature-Weather](Feature-Weather)
* **Settings:** [DataComponent-DataSettings](DataComponent-DataSettings) · [UI-Settings](UI-Settings)

---

## Conventions

* All persistent writes go through `DataHandler.getProfileData(player)`,
  which returns `(profileData, clientData)`. **Mutate the profile and
  immediately write the equivalent atom on `clientData`** — there is no
  automatic mirror.
* Every top-level key in `DefaultData.luau` should have a matching atom in
  `ReplicatedStorage.Client.ClientData/init.luau` if the client needs to
  observe it. Missing atoms are listed in `IgnoreDataStoreCheck.luau`.
* All RemoteEvents/Functions live in [`Network.luau`](Module-Network) and use
  `TypedRemote`. Do **not** create new remotes outside this module.
* Server-side cross-module signalling uses
  `ServerStorage.BindableEvents.*` (e.g. `TriggerWeatherEvent`, `GiveSpin`).
* Static config (eggs, brainrots, rebirths, codes, products, gamepass IDs,
  events, settings) lives under `ReplicatedStorage.Data.*` and
  `ReplicatedStorage.Shared.Info.*`. Server-only static info (currently just
  `Codes`) lives under `ServerStorage.Info`.
* Tag-driven components use the *module name* as the CollectionService tag —
  so a module called `EggModel` automatically binds to anything tagged
  `EggModel`. See [Bootstrap-GameController](Bootstrap-GameController) and
  [Bootstrap-GameService](Bootstrap-GameService) for the discovery loops.
