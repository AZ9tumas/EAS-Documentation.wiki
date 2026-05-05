# DataComponent — DataGroupRewards

**File:** [`src/ServerStorage/DataComponents/DataGroupRewards.luau`](../src/ServerStorage/DataComponents/DataGroupRewards.luau)

Daily Roblox group reward — claimable once every 24 h while a player is
in the configured Roblox group.

## Public API

| Function | Returns | Purpose |
| --- | --- | --- |
| `DataGroupRewards.claimGroupReward(player)` | `boolean, string?` | Validates group membership + cooldown, awards an Exclusive brainrot |

## Validation steps

1. `Players:GetService("GroupService"):GetGroupsAsync` (cached) — confirm membership.
2. `profileData.GroupRewardClaimTime + 24*3600 < getUTCtime()`.
3. `DataPlots.GiveBrainrotByRarity(player, "Exclusive")`.
4. `profileData.GroupRewardClaimTime = getUTCtime()`.
5. Push to atom; fire Success notification.

## Network

The remote is `Network.GroupRewards.Claimed` (C→S).

The world-side trigger is the `GroupChestPrompt` ProximityPrompt — see
[Component-GroupChestPrompt](Component-GroupChestPrompt) for the server tag,
and [Component-GroupChest](Component-GroupChest) for the client visuals.

## Common pitfalls

* `IsInGroupAsync` is rate-limited; the module caches positive results for the session.
* Awarding via `DataPlots.GiveBrainrotByRarity` will fail silently if the
  player's `Backpack.Brainrots` is full — surface a notification accordingly.
