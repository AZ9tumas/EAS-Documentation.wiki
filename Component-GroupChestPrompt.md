# Component — GroupChestPrompt (server)

**File:** [`src/ServerStorage/Main/ProximityPrompts/GroupChestPrompt.luau`](../src/ServerStorage/Main/ProximityPrompts/GroupChestPrompt.luau)

Server-side handler for the `GroupChestPrompt` ProximityPrompt name.

## Behaviour

```lua
return function(prompt, player)
    local granted, message = DataGroupRewards.claimGroupReward(player)
    if granted then
        Network.Notifications.Success:FireClient(player, message or "Group reward claimed!")
    else
        Network.Notifications.Warning:FireClient(player, message or "Already claimed today.")
    end
end
```

Registered automatically by [Service-ProximityPrompts](Service-ProximityPrompts).

## See also

* [DataComponent-DataGroupRewards](DataComponent-DataGroupRewards) — the validator.
* [Component-GroupChest](Component-GroupChest) — the matching client visual.
