# Module — PlayerCooldowns

**File:** [`src/ServerStorage/Modules/PlayerCooldowns.luau`](../src/ServerStorage/Modules/PlayerCooldowns.luau)

Thin wrapper around [PlayerAttributes](Module-PlayerAttributes) that uses
`workspace:GetServerTimeNow()` as the clock. Used by DataPlots and several
PurchaseHandlers to gate spammable actions.

## Public API

| Function | Returns | Purpose |
| --- | --- | --- |
| `PlayerCooldowns.set(player, name, durationSeconds)` | – | Marks `name` on cooldown for `durationSeconds` |
| `PlayerCooldowns.isOnCooldown(player, name)` | `boolean` | – |
| `PlayerCooldowns.timeLeft(player, name)` | `number` | Seconds remaining (negative if cleared) |
| `PlayerCooldowns.clear(player, name)` | – | Manual clear |

Cooldown timestamps live in `PlayerAttributes` and are wiped on PlayerRemoving.

## Example

```lua
local PlayerCooldowns = require(ServerStorage.Modules.PlayerCooldowns)

if PlayerCooldowns.isOnCooldown(player, "Steal") then return end
PlayerCooldowns.set(player, "Steal", 5)
```

## Common pitfalls

* Server-time, not UTC. Don't mix with `os.time()` callers.
* Cooldown names share a single namespace per player — pick descriptive prefixes.
