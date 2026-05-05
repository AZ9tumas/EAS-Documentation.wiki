# Controller — ClientDataSyncer

**File:** [`src/ReplicatedStorage/Client/Main/ClientDataSyncer.luau`](../src/ReplicatedStorage/Client/Main/ClientDataSyncer.luau)

Bridges the server-side per-player CharmSync to the client-side
[ClientData](Module-ClientData) atom registry.

## What it does

```lua
local clientSync = CharmSync.client({ atoms = ClientData })

Network.ClientData.Sync.OnClientEvent:Connect(function(payload)
    clientSync:sync(payload)

    if not localPlayer:GetAttribute("ClientDataLoaded") then
        localPlayer:SetAttribute("ClientDataLoaded", true)
    end
end)
```

The first sync flips `ClientDataLoaded` — see
[Bootstrap-Client-Runtime](Bootstrap-Client-Runtime).

## Common pitfalls

* `ClientDataLoaded` is a **one-way** attribute — once set it stays true even
  if the player loses connection.
* If you need a "post-loaded" hook, prefer subscribing to
  `LocalPlayer:GetAttributeChangedSignal("ClientDataLoaded")` instead of
  polling.
