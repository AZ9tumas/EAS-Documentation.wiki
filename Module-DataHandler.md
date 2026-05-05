# Module — DataHandler

**File:** [`src/ServerStorage/DataHandler.luau`](../src/ServerStorage/DataHandler.luau)

`DataHandler` is the **central per-player facade** for everything related to
profile data. Every server-side write to a persistent value must go through
the handler — DataComponents, PurchaseHandlers, Codes, Trades, etc. all
import it.

It is not a Knit service. It exposes plain functions and is required directly:

```lua
local DataHandler = require(ServerStorage.DataHandler)
local profileData, clientData = DataHandler.getProfileData(player)
```

## Public API

| Function | Returns | Notes |
| --- | --- | --- |
| `DataHandler.getProfileData(player)` | `(profileData, clientData)` | Both are `nil` until `playerAdded` has run |
| `DataHandler.purchaseIdCheckAsync(player, purchaseId, fn)` | `Enum.ProductPurchaseDecision` | Idempotent dev-product receipt; calls `fn(profileData, clientData)` only on first observation |
| `DataHandler.giveBadge(player, badgeName)` | – | Looks up `Shared.Info.Badges[name]` and calls `BadgeService:AwardBadge` if not already owned |
| `DataHandler.giveBadgeClassic(player, badgeId)` | – | Variant that takes a raw badge ID |
| `DataHandler.playerAdded(player, profileData)` | – | Called by `LoadPlayerDatastoreDataWithoutModule.server.luau`; do not call manually |
| `DataHandler.playerRemoving(player)` | – | Same |
| `DataHandler.latePlayerRemoving(player)` | – | Same |

## Data-component dispatcher

`DataHandler` enumerates `ServerStorage.DataComponents` once at module load,
sorts modules by their `LoadOrder` Roblox attribute (default 0), and
dispatches the following hooks to every component in order:

| Hook | When |
| --- | --- |
| `earlyPlayerAdded(player)` | Right after profile load, before atom hydration |
| `playerAdded(player)` | After atom hydration and CharmSync server is online |
| `characterAdded(player, character)` | Once for the current character and on every spawn |
| `playerRemoving(player)` | Before profile is saved |
| `latePlayerRemoving(player)` | After profile is saved |

If a component does not expose a hook it is silently skipped. Dispatch is
sequential, not parallel.

## Charm atom mirror

```
DefaultData      ────►   profileData (table on PlayerDataStore)
                              │
                              ▼  hydrate per atom on join
ClientData/init  ────►   clientData (per-player atom registry)
                              │
                              ▼  CharmSync.server -> Network.ClientData.Sync
                       Client.Main.ClientDataSyncer
```

* The atom registry shipped in `ReplicatedStorage.Client.ClientData/init.luau`
  is treated as a *template*. `DataHandler` deep-copies it per player.
* When you write `clientData.Cash(newValue)`, CharmSync detects the change
  and fires a delta-only payload over `Network.ClientData.Sync` to the
  owning player.
* Keys listed in `Client.ClientData.IgnoreDataStoreCheck` are not warned
  about during hydration.

## Receipt deduplication (`purchaseIdCheckAsync`)

```lua
DataHandler.purchaseIdCheckAsync(player, receipt.PurchaseId, function(profileData, clientData)
    profileData.RobuxSpent += pricePaid
    -- ... grant items / boosts ...
end)
```

* Inserts the purchase ID into `profileData.PurchaseIdCache` (capped at 100).
* Returns `Enum.ProductPurchaseDecision.PurchaseGranted` if the callback
  succeeds; `NotProcessedYet` on errors.
* The cap means very high-volume buyers may *theoretically* see receipt
  re-runs across servers; in practice 100 is sufficient because Roblox itself
  dedupes via DataStore semantics.

## Common pitfalls

* `getProfileData` will return `nil, nil` for a few moments at join time.
  Always guard:
  ```lua
  local profileData, clientData = DataHandler.getProfileData(player)
  if not profileData or not clientData then return end
  ```
* You **must** push to the atom yourself — atoms do not auto-mirror table
  fields. Forgetting `clientData.X(profileData.X)` after a write desyncs the
  UI.
* Avoid storing instances in atoms — only the `Plot` atom is allowed to hold
  a `Model`, because Charm/CharmSync ships values as JSON. `Plot` works
  because its replication is special-cased on the server side with a manual
  `clientData.Plot(plot)` write.
