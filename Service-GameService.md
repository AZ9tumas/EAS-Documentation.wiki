# Service — GameService

**File:** [`src/ServerScriptService/Server/Services/GameService.luau`](../src/ServerScriptService/Server/Services/GameService.luau)

Loaded by [Bootstrap-Server-Runtime](Bootstrap-Server-Runtime). Its
responsibilities are described in detail in
[Bootstrap-GameService](Bootstrap-GameService).

## Summary

* `init()` — empty.
* `onStart()` —
  1. Walks `ServerStorage.Components` recursively, treats each ModuleScript
     name as a CollectionService tag, registers `tagAdded`/`tagRemoved`.
  2. Iterates `ServerStorage.Main` and calls `init()` on every module that
     exposes one.
  3. Logs progress via `studioPrint`.

## See also

* [Bootstrap-GameService](Bootstrap-GameService) — the developer-facing how-to.
