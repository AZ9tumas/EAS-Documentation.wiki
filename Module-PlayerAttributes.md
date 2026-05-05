# Module — PlayerAttributes

**File:** [`src/ServerStorage/Modules/PlayerAttributes.luau`](../src/ServerStorage/Modules/PlayerAttributes.luau)

A **server-only**, non-replicated key/value store keyed by Player.
Conceptually identical to `Instance:SetAttribute` but the values are *not*
visible to clients. Used for ephemeral state that must not leak to the player
(internal cooldowns, gating flags, server-issued locks).

## Public API

| Function | Purpose |
| --- | --- |
| `PlayerAttributes.set(player, key, value)` | Write |
| `PlayerAttributes.get(player, key)` | Read |
| `PlayerAttributes.remove(player, key)` | Delete |
| `PlayerAttributes.observe(player, key, callback)` | Trove-managed callback fired on changes |

Values are cleared automatically on `PlayerRemoving`.

## Why use it instead of real attributes

Roblox attributes are auto-replicated to every client. That is undesirable for
things like:

* Ratelimit timestamps (`SpinCooldownEndsAt`)
* Internal flags (`IsMidStealing`, `MagicShieldUntil`)
* Auth tokens / tutorial gating (`__verifiedJoin`)

Use `PlayerAttributes` for any of those.

## Example

```lua
local PlayerAttributes = require(ServerStorage.Modules.PlayerAttributes)

PlayerAttributes.set(player, "MagicShieldUntil", os.time() + 600)
local until_ = PlayerAttributes.get(player, "MagicShieldUntil") or 0
```

## Common pitfalls

* Not auto-persisted. Refresh on each session if needed.
* Don't store Instances unless you also disconnect them on PlayerRemoving.
