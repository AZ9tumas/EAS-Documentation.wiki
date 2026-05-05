# Module — PlayerDataStore

**Files:**
* [`src/ServerScriptService/PlayerData/PlayerDataStore/init.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/init.luau)
* [`src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/DefaultData.luau)
* [`src/ServerScriptService/PlayerData/PlayerDataStore/LoadPlayerDatastoreDataWithoutModule.server.luau`](../src/ServerScriptService/PlayerData/PlayerDataStore/LoadPlayerDatastoreDataWithoutModule.server.luau)
* [`src/ServerScriptService/PlayerData/InitPlayerDataStore.server.luau`](../src/ServerScriptService/PlayerData/InitPlayerDataStore.server.luau)

`PlayerDataStore` is the third-party persistence module by **Ranu** (currently
v0.5.2m3). It is the **only** thing that talks to Roblox `DataStoreService` in
this game. Game code never imports it directly — it goes through
[DataHandler](Module-DataHandler).

## Configuration in `init.luau`

These constants are inlined at the top of the module and changing them is a
last resort. Highlights:

| Field | Value | Reason |
| --- | --- | --- |
| `Version` | `"0.5.2m3"` | Module version — also stamped into every saved profile under `__meta.version` |
| `BufferEncoder` | `true` | Compact buffer-based encoding. **Cannot be flipped after data has been saved with it.** |
| `MemoryStoreSessionLock` | `true` | Required in production servers |
| `BeSoftOnMemoryStoreErrors` | `true` | Soft-passes the second attempt to keep new joiners from being kicked |
| `InStudioUseDifferentDataStore` | `true` | Studio uses a totally separate keyspace |
| `EraseUser_Use_NormalDatastore_Always` | `true` | `:EraseUserData` deletes **production** data even from Studio |
| `Offline_Functions_Use_NormalDatastore_Always` | `true` | All offline ops touch production |
| `ExtraDelayToLoadPlayerData` | `1` | Delay between session lock and `playerAdded` callback |
| `DefaultWaitingTimeout` | `15` | Hard kick if profile fails to load in 15 s |

## Public API

(Used by `DataHandler` only — listed here for completeness.)

| Method | Purpose |
| --- | --- |
| `:GetData(player)` | Returns the live profile table for the player |
| `:GetValue(player, ...keys)` / `:FetchValue(...)` | Read nested keys |
| `:SetValue(player, value, ...keys)` | Write a nested key |
| `:UpdateData(player, fn)` | Atomic update via callback |
| `:Increment(player, n, ...keys)` | Numeric increment |
| `:Insert(player, value, ...keys)` | Append to a list |
| `:QueueInsert` | Buffered append |
| `:HasData(player)` | Cheap check used by hot paths |
| `:RemoveKey(player, ...keys)` | Delete a nested key |
| `:WaitForData(player)` | Blocks until profile is loaded or the player leaves |
| `:Reconcile(player)` | Re-run reconciliation against `DefaultData` |
| `:EraseUserData(userId)` | GDPR — wipes production data for a user even from Studio |

## Cross-server sync

`PlayerDataStore` exposes `MessageService` — a thin wrapper over
`MessagingService` that fans out updates to every server that has the
relevant player online. The game uses this to keep a consistent profile when
a player teleports or two sessions race. Only one session at a time can write
because of `MemoryStoreSessionLock`.

## DefaultData (profile template)

Every key in `DefaultData.luau` is the source of truth for the profile schema.
See [Module-DefaultData](Module-DefaultData) for the table.

## EraseUserData usage

```
require(ServerScriptService.PlayerData.PlayerDataStore):EraseUserData(123456789)
```

Run from the server command bar. Always wipes production. There is no
"undo".

## Common pitfalls

* Do not `require` this module in DataComponents — go through
  `DataHandler.getProfileData`.
* Adding fields to existing nested tables is safe (Reconcile fills them in
  automatically). **Removing** fields is not — ensure no live profile relies
  on them before you delete.
* `BufferEncoder = true` means saved blobs are not human-readable — to
  inspect a profile in Studio, hit `:GetData(player)` from the command bar.
