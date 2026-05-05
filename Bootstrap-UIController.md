# Bootstrap — UIController (client)

**File:** [`src/StarterPlayer/StarterPlayerScripts/Client/Controllers/UIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Client/Controllers/UIController.luau)

Sibling of [GameController](Bootstrap-GameController). Has its own controller
because the UI must be **moved into PlayerGui before any controller binds to
it** — the source-of-truth GUI templates ship as `Assets.Interface.PlayerGui`
inside ReplicatedStorage and are migrated at runtime.

## Phases

### `UIController.init`

```lua
for _, folder in pairs(assets.Interface.PlayerGui:GetChildren()) do
    folder.Parent = playerGui
    for _, gui in pairs(folder:GetChildren()) do
        if gui:IsA("ScreenGui") then gui.ResetOnSpawn = false end
    end
end
assets.Interface.PlayerGui:Destroy()
```

* Every direct child folder of `Assets.Interface.PlayerGui` (e.g. `HUD`,
  `Tabs`, `Overlays`, `NewUI`, `Templates`, `Notifications`) becomes a
  top-level child of `PlayerGui`.
* All ScreenGuis get `ResetOnSpawn = false` automatically.
* The original folder is destroyed so it can't be re-used.

### `UIController.onStart`

In production (not Studio), `InterfaceTabUtil.closeAllTabs()` runs first so
testing-only frames left visible in Studio do not survive into a real session.

Then it loads UI in three sweeps:

```lua
loadModules(true)              -- Components with `loadBeforeUI = true`
Loader.SpawnAll(...,  "init")  -- Everything under Interface/UI
loadModules()                  -- Remaining Components
```

* **`Interface/Components`** modules are tag-driven (CollectionService) just
  like `Client/Components`, but instances under `StarterGui` are filtered out
  to avoid double-binding.
* **`Interface/UI`** modules are batch-required via the `Loader` package and
  spawned with `init`. The `Loader.LoadDescendants` filter excludes anything
  whose parent is named `Components`.
* Modules can opt into the **early phase** by exposing
  `loadBeforeUI = true`; this is used for things like padding adjusters that
  need to see the GUIs in their pre-init layout.

## Adding a new UI screen

1. Create the GUI under `ReplicatedStorage.Assets.Interface.PlayerGui.<Folder>`
   in Studio.
2. Add `ReplicatedStorage.Client.Interface.UI/<Folder>/<Screen>.luau` with an
   `init()` function. It will be auto-loaded.
3. If the screen is a *tab* (opened/closed by `InterfaceTabUtil`), put it
   under `PlayerGui.Tabs` or `PlayerGui.NewUI.Frames`. See the redirect
   table in [Module-InterfaceTabUtil](Module-InterfaceTabUtil) for legacy →
   NewUI mappings.

## Common pitfalls

* If you add a UI module under `Interface/UI/Components`, it will *not* be
  auto-loaded because the `Loader.LoadDescendants` filter excludes those.
  Components live in `Interface/Components` (tag-driven), not under
  `Interface/UI`.
* Fonts/styles assume the GUIs have already migrated to PlayerGui. Any
  `playerGui.HUD…` reference taken at module load time *will* yield, since
  `init` runs after migration.
