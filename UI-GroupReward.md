# UI — Group Reward

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/GroupReward.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/GroupReward.luau)

Shows the daily group-reward claim screen. Tab name: `GroupReward`.

## Behaviour

* Re-renders on `ClientData.LastGroupRewardClaimTime` change.
* Displays time remaining until next claim, or a `Claim` button when ready.
* The Claim button fires the chest's ProximityPrompt (the actual grant is
  server-side via [Component-GroupChestPrompt](Component-GroupChestPrompt)).

## See also

* [Feature-GroupRewards](Feature-GroupRewards)
