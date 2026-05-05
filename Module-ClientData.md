# Module — ClientData

**Files:**
* [`src/ReplicatedStorage/Client/ClientData/init.luau`](../src/ReplicatedStorage/Client/ClientData/init.luau)
* [`src/ReplicatedStorage/Client/ClientData/IgnoreDataStoreCheck.luau`](../src/ReplicatedStorage/Client/ClientData/IgnoreDataStoreCheck.luau)
* [`src/ReplicatedStorage/Client/Main/ClientDataSyncer.luau`](../src/ReplicatedStorage/Client/Main/ClientDataSyncer.luau)

`ClientData` is the **per-player Charm atom registry** that mirrors a subset
of the player's profile. It is the only data the UI is ever supposed to read.

> **`ClientData` is required from both server and client.** On the server,
> [DataHandler](Module-DataHandler) deep-copies it per-player and uses the
> copy as the authoritative server-side mirror. On the client, the singleton
> instance is hydrated from `Network.ClientData.Sync` payloads.

## Atom registry

Every entry below is a `Charm.atom(default)`:

| Atom | Default | Mirrored from profile key | Notes |
| --- | --- | --- | --- |
| `Cash` | `0` | `Cash` | |
| `Candy` | `0` | `Candy` | |
| `Mutations` | `0` | `Mutations` | |
| `Rebirths` | `0` | `Rebirths` | |
| `LastDailyRewardTime` | `0` | `LastDailyRewardTime` | |
| `HasCompletedTutorial` | `false` | `HasCompletedTutorial` | |
| `TutorialStep` | `1` | `TutorialStep` | |
| `EggsReceived` / `EggsPlaced` / `EggsHatched` | `0` | same | Display-only counters |
| `Plot` | `nil :: Model?` | – (server sets at join) | The actual `workspace.Bases.Base*` model |
| `PlotData` | (default `Types.PlotData`) | `PlotData` | Floors / SpinInfo / RollsInfo |
| `Index` | `{}` | `Index` | `[tier] = { [brainrotName] = true }` |
| `Backpack` | `{ Eggs = {}, Brainrots = {} }` | `Backpack` | |
| `Gamepasses` | `{}` | `Gamepasses` | |
| `GroupRewardClaimTime` | `0` | `GroupRewardClaimTime` | |
| `RobuxSpent` / `Playtime` / `FirstTimePlayed` | `0` | same | |
| `CurrentSessionTime` | `0` | – | UTC, set client-side from server time |
| `LeftSessionAt` | `0` | `LeftSessionAt` | |
| `Spins` | `0` | `Spins` | |
| `NextSpinAt` | `0` | `NextSpinAt` | |
| `Settings` | (default settings) | `Settings` | |

If you add a profile key that should be visible to UI, add a matching atom
here. If the key is server-only, list it in `IgnoreDataStoreCheck.luau` to
suppress the join-time warning.

## ClientDataSyncer (client-side)

```lua
Network.ClientData.Sync.OnClientEvent:Connect(function(payload)
    CharmSync.client(ClientData):sync(payload)
    if not LocalPlayer:GetAttribute("ClientDataLoaded") then
        LocalPlayer:SetAttribute("ClientDataLoaded", true)
    end
end)
```

The first payload flips the `ClientDataLoaded` attribute, which unblocks
[Bootstrap-Client-Runtime](Bootstrap-Client-Runtime).

## Reading atoms

```lua
local Charm = require(ReplicatedStorage.Packages.Charm)
local ClientData = require(ReplicatedStorage.Client.ClientData)

print(ClientData.Cash())                       -- read current value

Charm.subscribe(ClientData.Cash, function(new, old)
    print("Cash changed", old, "->", new)
end)
```

## Common pitfalls

* On the **server**, this module returns the *template* — not a per-player
  copy. To write to the per-player mirror, always go through
  `DataHandler.getProfileData(player)`.
* On the client, the first synchronous read may return defaults (`0` /
  `false`) even when the server profile has a different value, because the
  initial sync is async. UI should subscribe rather than read once.
* `ClientData.Plot` is a Roblox `Model` reference. It's *not* persisted on
  the profile — DataPlots assigns it at session start.
