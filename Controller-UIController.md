# Controller — UIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Client/Controllers/UIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Client/Controllers/UIController.luau)

Boots all UI. See [Bootstrap-UIController](Bootstrap-UIController) for the
phases.

## Summary

* `init()` — Migrates `Assets.Interface.PlayerGui.*` to `playerGui`, sets
  `ResetOnSpawn = false` on every ScreenGui.
* `onStart()` —
  1. In production, calls `InterfaceTabUtil.closeAllTabs()`.
  2. Loads `Interface/Components` modules with `loadBeforeUI = true`.
  3. Loads every `Interface/UI` module via `Loader.SpawnAll`.
  4. Loads remaining `Interface/Components`.
