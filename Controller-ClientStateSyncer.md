# Controller — ClientStateSyncer

**File:** [`src/ReplicatedStorage/Client/Main/ClientStateSyncer.luau`](../src/ReplicatedStorage/Client/Main/ClientStateSyncer.luau)

The client-side counterpart to [Service-ServerStateSyncer](Service-ServerStateSyncer).

## What it does

```lua
local clientSync = CharmSync.client({ atoms = SyncedState })

Network.State.Sync.OnClientEvent:Connect(function(payload)
    clientSync:sync(payload)
end)

Network.State.Request:FireServer()  -- request a snapshot once
```

The initial `Request` ensures the client gets a full state on join even
though `connect`'s replay-on-hydrate is server-controlled.

## Reading

```lua
local SyncedState = require(ReplicatedStorage.Shared.SyncedState)
print(SyncedState.LeaderboardCache())
```
