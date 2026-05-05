# Bootstrap — PlayerData

**Files:**
* [`src/ServerScriptService/PlayerData/InitPlayerDataStore.server.luau`](../src/ServerScriptService/PlayerData/InitPlayerDataStore.server.luau) — earliest-running script that requires `PlayerDataStore`.
* [`src/ServerScriptService/PlayerData/PlayerDataStore/LoadPlayerDatastoreDataWithoutModule.server.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/LoadPlayerDatastoreDataWithoutModule.server.luau) — wires Player lifecycle into `DataHandler`.
* [`src/ServerScriptService/PlayerData/PlayerDataStore/init.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/init.luau) — the `PlayerDataStore` module (Ranu, v0.5.2m3).
* [`src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau) — profile template.

## Why this is its own bootstrap

Persistence has to be online **before** any DataComponent runs, because every
DataComponent expects `DataHandler.getProfileData(player)` to return a live
profile. PlayerData therefore has its own dedicated init chain that runs
independently of [Bootstrap-Server-Runtime](Bootstrap-Server-Runtime).

## Sequence of events on `PlayerAdded`

```
1. PlayerDataStore acquires MemoryStore session lock.
2. PlayerDataStore loads encoded buffer from DataStore, decodes it
   (BufferEncoder), reconciles against DefaultData.
3. PlayerDataStore sets `ExtraDelayToLoadPlayerData = 1` second to give
   other systems time.
4. The wrapper script sets the attribute `ProfileLoaded = true`.
5. DataHandler.earlyPlayerAdded(player) — fired on every DataComponent
   (currently unused by most).
6. DataHandler.playerAdded(player, profileData):
     * Deep-copies the empty Charm atom registry from `Client.ClientData`.
     * Hydrates each atom from the matching key on profileData.
     * Attaches a `CharmSync.server` syncer that fires `Network.ClientData.Sync`
       on every atom write.
     * Calls `:hydrate(player)` so the client gets an initial snapshot.
     * Calls `playerAdded` on every DataComponent in LoadOrder ascending.
7. The character is observed; DataHandler.characterAdded fires every
   DataComponent's `characterAdded` handler.
```

## Sequence on `PlayerRemoving`

```
1. DataHandler.playerRemoving(player) → calls playerRemoving on every DataComponent.
2. The CharmSync trove for that player is destroyed.
3. PlayerDataStore writes the profile back to the DataStore and releases the
   session lock. 4MB hard cap.
4. DataHandler.latePlayerRemoving(player) is invoked for any final cleanup.
```

## Profile template

See [Module-DefaultData](Module-DefaultData) for the full schema. Only top-
level keys are guaranteed; nested tables (Backpack, PlotData, Index, etc.) are
typed in [`Shared.Types.luau`](Module-Types).

## Important PlayerDataStore configuration (set in `init.luau`)

| Field | Value | Notes |
| --- | --- | --- |
| `Version` | `"0.5.2m3"` | Module version |
| `BufferEncoder` | `true` | Compact encoding; **do not flip after data exists** |
| `MemoryStoreSessionLock` | `true` | Required in production |
| `BeSoftOnMemoryStoreErrors` | `true` | Soft-passes second attempt to keep players in |
| `InStudioUseDifferentDataStore` | `true` | Studio is fully isolated from production |
| `EraseUser_Use_NormalDatastore_Always` | `true` | Studio `:EraseUserData` deletes **production** data |
| `Offline_Functions_Use_NormalDatastore_Always` | `true` | Same for offline ops |
| `ExtraDelayToLoadPlayerData` | `1` | Delays load by 1 s to avoid race conditions |
| `DefaultWaitingTimeout` | `15` | Kicks player after 15 s of waiting |

> **GDPR.** From the Studio command line:
> `require(ServerScriptService.PlayerData.PlayerDataStore):EraseUserData(userId)`.

## Common pitfalls

* DataComponents that read profile inside `playerAdded` must check that the
  profile is non-nil — `EraseUserData` and rare load failures still surface as `nil`.
* Never call `PlayerDataStore:GetData` from a DataComponent — go through
  `DataHandler.getProfileData(player)`. The handler is the only place that
  knows about the per-player Charm atom mirror.
* If you add a new top-level key to `DefaultData`, you must also add a
  matching atom in `Client.ClientData/init.luau` *or* list it in
  `Client.ClientData.IgnoreDataStoreCheck`. Otherwise `DataHandler` will warn
  on every join.
