# DataComponent — DataPrompts

**File:** [`src/ServerStorage/DataComponents/DataPrompts.luau`](../src/ServerStorage/DataComponents/DataPrompts.luau)

Placeholder for in-world favourite prompts. Currently a stub — no remotes
hooked, no profile keys mutated. Kept registered so the file is auto-loaded
by `DataHandler` when activated.

## Status

* `init` and `playerAdded` are present but no-op.
* `Network.Prompts.*` is reserved in `Network.luau` for the future feature.

If you reactivate this, the conventional shape is:

```lua
Network.Prompts.Trigger.OnServerEvent:Connect(function(player, promptName)
    -- validate, do something
end)
```
