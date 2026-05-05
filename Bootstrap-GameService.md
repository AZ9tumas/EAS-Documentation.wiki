# Bootstrap — GameService

**File:** [`src/ServerScriptService/Server/Services/GameService.luau`](../src/ServerScriptService/Server/Services/GameService.luau)

Loaded by [Bootstrap-Server-Runtime](Bootstrap-Server-Runtime). It is the
**only** server service in the standard Knit-style Services folder; everything
else lives outside that folder.

## Responsibilities

`GameService.onStart` performs three sequential phases:

### 1. Tag-driven components

Recursively iterates every `ModuleScript` under `ServerStorage.Components` (if
present) and treats the script's name as a **CollectionService tag**. For
each tagged instance:

```lua
module.tagAdded(instance)         -- on initial load
CollectionService:GetInstanceAddedSignal(tag):Connect(module.tagAdded)
CollectionService:GetInstanceRemovedSignal(tag):Connect(module.tagRemoved)
```

> **Note.** `ServerStorage.Components` is *currently empty* in the live
> codebase. The mechanism is preserved for symmetry with the client. If you
> need to bind server logic to instances tagged in Studio, drop a module here
> and name it after the tag.

### 2. ServerStorage.Main modules

Iterates `ServerStorage.Main` and calls `init()` on every module that exposes
one. Currently:

| Module | Purpose |
| --- | --- |
| [`ServerStateSyncer`](Service-ServerStateSyncer) | Mirrors `Shared.SyncedState` atoms to clients via `Network.State.Sync` |
| [`ProximityPrompts`](Service-ProximityPrompts) | Dispatches `ProximityPromptService.PromptTriggered` to per-prompt-name modules under `ProximityPrompts/` |

### 3. Logging

`studioPrint` is used to mark progress. In Studio you'll see
`Server Finished Loading Components` then
`Server Finished Loading Main Components` in the output.

## Why not load DataComponents here?

`DataComponents` are **per-player** initialisers and are dispatched by
[DataHandler](Module-DataHandler) on `PlayerAdded`, not by `GameService`.
`GameService` only handles **server-global** initialisation.

## Adding new global server systems

* **Tag-bound logic** (e.g. behaviour for a model placed in Workspace) →
  drop a module in `ServerStorage.Components/<TagName>.luau` exposing
  `tagAdded(instance)` and optional `tagRemoved(instance)`.
* **Singleton init** (e.g. a global timer, a leaderboard refresher) →
  drop a module in `ServerStorage.Main/MyThing.luau` exposing `init()`.
* **Per-player init** → add a module to `ServerStorage.DataComponents`.
* **Independent script** (admin, conveyors, weather loop) → drop a
  `*.server.luau` script under `ServerScriptService.General/` or
  `ServerScriptService.Admin/`.
