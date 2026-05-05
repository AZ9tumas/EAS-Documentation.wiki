# Bootstrap — Client Runtime

**File:** [`src/StarterPlayer/StarterPlayerScripts/Client/Runtime.client.luau`](../src/StarterPlayer/StarterPlayerScripts/Client/Runtime.client.luau)

The earliest client-side script. It blocks on `LocalPlayer:GetAttribute("ProfileLoaded")`
and *then* loads every controller in two passes (`init` → `onStart`).

```lua
PlayerGui.HUD.Status.Loading.Visible = true

repeat task.wait(0.1) until LocalPlayer:GetAttribute("ProfileLoaded")

local modules = script.Parent.Controllers:GetChildren()
for _, m in ipairs(modules) do loadModule(m, "init") end
for _, m in ipairs(modules) do loadModule(m, "onStart") end
```

After both passes, a parallel task waits on `ClientDataLoaded` and hides the
loading frame:

```lua
if not LocalPlayer:GetAttribute("ClientDataLoaded") then
    repeat task.wait(0.1) until LocalPlayer:GetAttribute("ClientDataLoaded")
end
LoadingFrame.Visible = false
```

## What is loaded

`StarterPlayerScripts/Client/Controllers/` contains:

| Controller | Page |
| --- | --- |
| [`GameController`](Controller-GameController) | Loads `Client/Main`, `Client/Components` (tag-driven), `Client/Misc`, `Client/Character` and the per-character dispatcher |
| [`UIController`](Controller-UIController) | Migrates `Assets.Interface.PlayerGui` → real `PlayerGui`, then loads `Interface/Components` and `Interface/UI` modules |

## The two attribute gates

| Attribute | Set by | Meaning |
| --- | --- | --- |
| `ProfileLoaded` | `LoadPlayerDatastoreDataWithoutModule.server.luau` | Profile is in memory, DataComponents have run their `playerAdded` |
| `ClientDataLoaded` | `ClientDataSyncer` (after first sync payload) | All Charm atoms are populated locally; safe to subscribe and read |
| `ClientSignaledLoaded` | Server-side, fired back on `Network.ClientData.ClientSignaledLoaded:FireServer()` | Used by `DataGamepasses.checkForOwnedGamepasses` to wait until the client is fully ready |

## Loading-screen contract

* `PlayerGui.HUD.Status.Loading` is shown *immediately* on script execution.
* The script never hides the loading frame on its own — it relies on the
  `ClientDataLoaded` attribute. Any controller that fires before that
  attribute is set is responsible for not assuming atoms have meaningful
  values yet.

## Common pitfalls

* Do not call `init` work that requires Charm data — only `onStart` runs
  after `ProfileLoaded`. If you need atoms, subscribe inside `onStart` and
  treat the first synchronous call as having default-template values.
* Adding a third controller to `Controllers/` is rare. Prefer adding modules
  under `ReplicatedStorage.Client.Main` (loaded by `GameController.onStart`)
  for general singleton logic.
