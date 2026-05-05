# UI — Daily Rewards

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/DailyRewards.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/DailyRewards.luau)

Shows the daily-reward countdown timer next to the HUD reward icon
(`playerGui.HUD.Buttons.RightIcons.Reward`).

## Behaviour

* Reads `ClientData.LastDailyRewardTime` and computes
  `nextAvailable = last + 24*3600`.
* While `now < nextAvailable`, displays `HH:MM:SS` countdown.
* When ready, replaces text with `Claim!` and the button fires
  `Network.DailyRewards.Claim:FireServer()`.

## See also

* [Feature-DailyRewards](Feature-DailyRewards)
