# Bootstrap — Server Runtime

**File:** [`src/ServerScriptService/Server/Runtime.server.luau`](../src/ServerScriptService/Server/Runtime.server.luau)

The earliest server-side script. It loads every module under
`ServerScriptService.Server.Services` in two passes (`init` then `onStart`).

```lua
local modules = script.Parent.Services:GetChildren()
for _, module in ipairs(modules) do loadModule(module, "init") end
for _, module in ipairs(modules) do loadModule(module, "onStart") end
```

`loadModule` only fires the method if it exists; missing methods are silently
skipped.

## What is loaded

`ServerScriptService.Server.Services/` only contains:

| Module | Page |
| --- | --- |
| [`GameService`](Service-GameService) | Tag-driven `ServerStorage.Components` loader and `ServerStorage.Main` initialiser |

> **Important.** Runtime intentionally ignores `ServerScriptService.Service.*`
> (the singular folder), `ServerScriptService.Admin.*`, and
> `ServerScriptService.General.*`. Those run as their own `*.server.luau`
> scripts. See [Bootstrap-PlayerData](Bootstrap-PlayerData) for the data-layer
> entry point that boots independently.

## Two-pass rationale

Pass `init` is meant for *registering* (creating signals, building caches).
Pass `onStart` is meant for *connecting* (wiring CollectionService, kicking
off background loops). The pattern is intentional even though only one
service currently exists — new services should follow it.

## Adding a new server service

1. Create `Server/Services/MyService.luau` returning a table with optional
   `init()` and `onStart()`.
2. The Runtime picks it up automatically — no registration required.
3. If you also need per-player lifecycle hooks (`playerAdded`,
   `playerRemoving`, etc.), prefer creating a **DataComponent** under
   `ServerStorage.DataComponents` instead — those are dispatched by
   [DataHandler](Module-DataHandler) and run *after* the profile is loaded.

## Common pitfalls

* `Runtime.server.luau` does **not** wait for the player profile system to be
  ready. If your service needs profiles, listen to attribute changes
  (`ProfileLoaded`, `ClientSignaledLoaded`) inside `onStart`.
* Throwing inside `init` or `onStart` aborts the load chain for that pass —
  every service `init` must be defensive.
