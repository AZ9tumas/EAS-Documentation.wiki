# Module — PlayerConnections

**File:** [`src/ServerStorage/Modules/PlayerConnections.luau`](../src/ServerStorage/Modules/PlayerConnections.luau)

Trove-like per-player cleanup container. Anything you `add` is automatically
disposed when the player leaves. Used wherever a piece of code creates a
listener that should outlive a single function call but die with the player.

## Public API

| Function | Purpose |
| --- | --- |
| `PlayerConnections.add(player, item)` | Adds anything cleanable to the player's bin |
| `PlayerConnections.remove(player, item)` | Manual remove + clean |
| `PlayerConnections.cleanAll(player)` | Clean everything (called automatically on leave) |

## Supported `item` types

| Kind | How it's cleaned |
| --- | --- |
| `RBXScriptConnection` | `:Disconnect()` |
| `Instance` | `:Destroy()` |
| `thread` (coroutine) | `task.cancel(thread)` |
| `function` | called with no args |
| `table` with `.Destroy` / `:Disconnect` / `:Clean` / `:Cleanup` / `:Cancel` / `:Stop` | matching method invoked |

## Example

```lua
local conn = player.CharacterAdded:Connect(handler)
PlayerConnections.add(player, conn)

local trove = Trove.new()
PlayerConnections.add(player, trove)
```

## Common pitfalls

* If your object exposes multiple of `Destroy`/`Clean`/`Stop`, only the first
  match is called (in the order listed above). Be careful with custom
  classes that have both.
* Bins are keyed by Player instance — don't reference them after the player
  leaves.
