# Feature — Daily Rewards

A 24-hour cooldown grant of cash + eggs. Tracks the last claim time on the
profile.

## Profile field

* `LastDailyRewardTime` — UTC seconds.

## Network

| Remote | Direction |
| --- | --- |
| `Network.DailyRewards.Claim` | C→S |

## Server side

A small handler (currently inline in `DataHandler`/`DataComponents`) compares
`profileData.LastDailyRewardTime + 24 * 3600` to `getUTCtime()`. On success:

1. Awards cash via `DataCash.giveCash(player, amount, { not_affected_by_multiplier = true })`.
2. Optionally `DataPlots.GiveEgg(player, eggName)` for a daily egg.
3. Updates `LastDailyRewardTime` and pushes the atom.

## Client UI

[UI-DailyRewards](UI-DailyRewards) shows a countdown timer next to the
HUD's `Reward` button (`playerGui.HUD.Buttons.RightIcons.Reward`). When the
timer reaches 0 it shows `"Claim!"`. Pressing the button fires `Claim`.
