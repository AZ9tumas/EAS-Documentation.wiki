# Controller — GameController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Client/Controllers/GameController.luau`](../src/StarterPlayer/StarterPlayerScripts/Client/Controllers/GameController.luau)

Boots every non-UI client subsystem. See
[Bootstrap-GameController](Bootstrap-GameController) for the developer-facing
description of phases.

## Summary

* `init()` — empty.
* `onStart()` —
  1. Materialises `ClientData`.
  2. Init's `Client/Main/*` modules (`ClientDataSyncer`, `ClientStateSyncer`).
  3. Tag-binds `Client/Components/*` via CollectionService.
  4. Init's `Client/Misc/*` (`ChatMessages`, `Music`).
  5. Init's `Client/Character/*` and registers character-spawn dispatcher.
  6. Fires `Network.ClientData.ClientSignaledLoaded` once `ClientDataLoaded`
     attribute is set.
