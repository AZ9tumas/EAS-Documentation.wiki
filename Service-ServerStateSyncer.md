# Service — ServerStateSyncer

**File:** [`src/ServerStorage/Main/ServerStateSyncer.luau`](../src/ServerStorage/Main/ServerStateSyncer.luau)

Owned by [GameService](Service-GameService) (loaded as part of the
`ServerStorage.Main` sweep). Provides the server-side
[CharmSync](Module-SyncedState) for the *global* `SyncedState` atom registry.

## What it does

```lua
local serverSync = CharmSync.server({ atoms = SyncedState })

serverSync:connect(function(player, payload)
    Network.State.Sync:FireClient(player, payload)
end)

Network.State.Request.OnServerEvent:Connect(function(player)
    serverSync:hydrate(player)
end)
```

## Reading / writing

* On the server, write to `SyncedState` directly:
  ```lua
  SyncedState.WeatherEvents({ … })
  ```
  CharmSync will diff and fan out the change to every connected player.
* On the client, the matching [Controller-ClientStateSyncer](Controller-ClientStateSyncer)
  receives `Network.State.Sync` and applies the payload.

## See also

* [Module-SyncedState](Module-SyncedState) — atom shape.
* [DataComponent-DataLeaderboards](DataComponent-DataLeaderboards) — primary writer.
