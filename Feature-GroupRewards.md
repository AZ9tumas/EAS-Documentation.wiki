# Feature — Group Rewards

A daily-claim Roblox group reward. The player must be in the configured
Roblox group (ID hard-coded in [DataGroupRewards](DataComponent-DataGroupRewards)).

## Flow

```
Player approaches GroupChest
   │ Touch / proximity
   ▼
Client: Component-GroupChest opens GroupReward tab
   │
   ▼
Player presses Claim → GroupChestPart ProximityPrompt fires
   │ ProximityPromptService -> Service-ProximityPrompts
   ▼
Server: Component-GroupChestPrompt -> DataGroupRewards.claimGroupReward
   │
   ├── Not in group       → Warning notification
   ├── 24h not elapsed    → Warning notification
   └── Granted            → DataPlots.GiveBrainrotByRarity("Exclusive")
                            + Success notification
```

## See also

* [DataComponent-DataGroupRewards](DataComponent-DataGroupRewards)
* [Component-GroupChest](Component-GroupChest)
* [Component-GroupChestPrompt](Component-GroupChestPrompt)
* [UI-GroupReward](UI-GroupReward)
