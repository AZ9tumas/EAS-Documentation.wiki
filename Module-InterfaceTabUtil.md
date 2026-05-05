# Module — InterfaceTabUtil

**File:** [`src/ReplicatedStorage/Client/Interface/Utility/InterfaceTabUtil.luau`](../src/ReplicatedStorage/Client/Interface/Utility/InterfaceTabUtil.luau)

The single tab manager for every modal panel in the game. UI scripts open
panels by *name*, not by `Frame.Visible = true`, so the controller can apply
camera/blur transitions and emit `OnTabOpen` / `OnTabClose` signals.

## Public API

| Function | Returns | Purpose |
| --- | --- | --- |
| `findTab(tabName)` | `GuiObject?` | Resolves a tab name to its frame, applying redirects |
| `openTab(tabName)` | `GuiObject?` | Closes everything else, opens the requested tab |
| `closeAllTabs()` | – | Closes everything currently visible |
| `isTabOpen(tabName)` | `boolean` | – |
| `OnTabOpen` | `Signal<string>` | Fires the tab name on every open |
| `OnTabClose` | `Signal<string>` | Fires the tab name on every close |

## Tab redirects

Legacy tab names (still hard-coded in some open() calls) are mapped to their
`NewUI` equivalents:

```luau
local TAB_REDIRECTS = {
    Rebirth      = "Rebirths",
    Index        = "Index",
    Trading      = "TradeList",
    Shop         = "Store",
    MutationInfo = "Mutation",
}
```

So `openTab("Rebirth")` ends up showing `playerGui.NewUI.Frames.Rebirths`.

## Resolution order

`findTab(name)` looks in the following order:

1. `playerGui.NewUI.Frames[name]` (NewUI panel)
2. `playerGui.Tabs[name]` (legacy panel)
3. `playerGui[name]` (top-level fallback)

If still missing, the redirect is applied and the lookup is retried.

## Side effects on open/close

* Camera FOV is animated via `ripple` (the spring library shipped under
  `Shared.Classes.ripple`) for a subtle zoom-in feel on open.
* `Lighting.Blur.Size` is animated up to 12 on open and back to 0 on close —
  one shared blur instance, not per-tab.
* The previously-open tab (if any) is closed before the new one opens; only
  one tab is visible at a time.
* `OnTabOpen` / `OnTabClose` signals are fired *after* the visibility flip.

## Usage

```lua
local InterfaceTabUtil = require(ReplicatedStorage.Client.Interface.Utility.InterfaceTabUtil)

InterfaceTabUtil.openTab("Store")
InterfaceTabUtil.OnTabOpen:Connect(function(name)
    print("Opened", name)
end)

closeButton.MouseButton1Click:Connect(InterfaceTabUtil.closeAllTabs)
```

## Common pitfalls

* Setting a frame's `Visible` to `false` directly does not unblur lighting
  or fire `OnTabClose`. Always go through `closeAllTabs()` or a programmatic
  `Visible = false` followed by manually firing `OnTabClose`.
* The redirect table is hard-coded. Adding a new tab named after a legacy
  one requires either updating the table or using the new name everywhere.
* `closeAllTabs()` runs once at `UIController.onStart` to clear any
  Studio-leftover panels — opening a tab in `init` will be undone.
