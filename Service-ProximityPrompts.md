# Service — ProximityPrompts

**Files:**
* [`src/ServerStorage/Main/ProximityPrompts/init.luau`](../src/ServerStorage/Main/ProximityPrompts/init.luau)
* [`src/ServerStorage/Main/ProximityPrompts/GroupChestPrompt.luau`](../src/ServerStorage/Main/ProximityPrompts/GroupChestPrompt.luau)

Generic dispatcher for `ProximityPromptService.PromptTriggered`. Each
sub-module under `ProximityPrompts/` registers itself by name (matching the
prompt's `Name` property in Workspace).

## How it works

```lua
ProximityPromptService.PromptTriggered:Connect(function(prompt, player)
    local handler = handlers[prompt.Name]
    if handler then handler(prompt, player) end
end)
```

## Currently registered prompts

| Prompt | Module | Effect |
| --- | --- | --- |
| `GroupChestPrompt` | `GroupChestPrompt.luau` | Calls `DataGroupRewards.claimGroupReward(player)` and fires Success/Fail notifications |

## Adding a new prompt

1. Drop `MyPrompt.luau` in `ServerStorage.Main.ProximityPrompts/`.
2. Make it return `function(prompt, player) … end`.
3. Place a ProximityPrompt named `MyPrompt` somewhere in workspace.
4. The dispatcher picks it up at server start.
