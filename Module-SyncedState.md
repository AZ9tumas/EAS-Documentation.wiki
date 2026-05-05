# Module — SyncedState

**Files:**
* [`src/ReplicatedStorage/Shared/SyncedState.luau`](../src/ReplicatedStorage/Shared/SyncedState.luau)
* [`src/ServerStorage/Main/ServerStateSyncer.luau`](../src/ServerStorage/Main/ServerStateSyncer.luau)
* [`src/ReplicatedStorage/Client/Main/ClientStateSyncer.luau`](../src/ReplicatedStorage/Client/Main/ClientStateSyncer.luau)

`SyncedState` is the **global** Charm atom registry — every player sees the
same values. It complements [ClientData](Module-ClientData) (which is
per-player). Used for things every server publishes once but every client
needs to render.

## Atoms

| Atom | Default | Owned by |
| --- | --- | --- |
| `LeaderboardCache` | `{}` | [DataLeaderboards](DataComponent-DataLeaderboards) |
| `LeaderboardNextUpdateTime` | `0` | DataLeaderboards |
| `CurrentSessionTime` | `0` | A periodic server tick |
| `WeatherEvents` | `{}` | [Module-Weather](Module-Weather) |

## Replication

`ServerStateSyncer.init()` does:

```lua
local serverSync = CharmSync.server({ atoms = SyncedState })

serverSync:connect(function(player, payload)
    Network.State.Sync:FireClient(player, payload)
end)

Network.State.Request.OnServerEvent:Connect(function(player)
    serverSync:hydrate(player)
end)
```

`ClientStateSyncer.init()` mirrors:

```lua
local clientSync = CharmSync.client({ atoms = SyncedState })

Network.State.Sync.OnClientEvent:Connect(function(payload)
    clientSync:sync(payload)
end)

Network.State.Request:FireServer()  -- ask for full snapshot once
```

## Reading

```lua
local SyncedState = require(ReplicatedStorage.Shared.SyncedState)
print(SyncedState.LeaderboardCache())

Charm.subscribe(SyncedState.WeatherEvents, function(new)
    -- update HUD weather banner
end)
```

## Common pitfalls

* `SyncedState` is **shared** with the server — but on the server, you write
  through it directly (it's the same module). Don't deep-copy it.
* All values must be JSON-safe. Don't put Instances on these atoms.
* Updates fan out to every player on every change; keep payload sizes small.
  The leaderboard cache is rate-limited to 60 s in `DataLeaderboards`.
