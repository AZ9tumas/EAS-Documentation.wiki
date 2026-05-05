# Bootstrap — GameController (client)

**File:** [`src/StarterPlayer/StarterPlayerScripts/Client/Controllers/GameController.luau`](../src/StarterPlayer/StarterPlayerScripts/Client/Controllers/GameController.luau)

Loaded by [Bootstrap-Client-Runtime](Bootstrap-Client-Runtime) in the second
pass (`onStart`). Boots every non-UI client subsystem.

## Phases

`GameController.onStart` runs five sequential phases:

### 1. ClientData materialisation

```lua
require(ReplicatedStorage.Client.ClientData)
```

This forces the atom registry to instantiate so the
[ClientDataSyncer](Controller-ClientDataSyncer) can populate it.

### 2. `Client.Main` modules

Iterates every direct child `ModuleScript` of `ReplicatedStorage.Client.Main`
and calls `init()`. These are *singleton* per-client services:

| Module | Page |
| --- | --- |
| [`ClientDataSyncer`](Controller-ClientDataSyncer) | Wires `Network.ClientData.Sync` → Charm |
| [`ClientStateSyncer`](Controller-ClientStateSyncer) | Wires `Network.State.Sync` ↔ `SyncedState` |

### 3. Tag-driven `Client.Components`

Recursively walks `ReplicatedStorage.Client.Components/**` and treats each
ModuleScript name as a CollectionService tag. For each tag:

```lua
module.tagAdded(instance)         -- once for each existing tagged instance
CollectionService:GetInstanceAddedSignal(tag):Connect(module.tagAdded)
CollectionService:GetInstanceRemovedSignal(tag):Connect(module.tagRemoved)
```

The currently shipped components are listed under
[Component-EggModel](Component-EggModel),
[Component-MutatingModel](Component-MutatingModel),
[Component-GroupChest](Component-GroupChest),
[Component-LeaderboardPart](Component-LeaderboardPart),
[Component-SellMerchant](Component-SellMerchant),
[Component-ShopMerchant](Component-ShopMerchant).

### 4. `Client.Misc` modules

Iterates `ReplicatedStorage.Client.Misc` and calls `init()` on each:

| Module | Purpose |
| --- | --- |
| `ChatMessages` | Listens to `Network.Chat.DisplayChatMessage` and pushes server-issued chat lines into TextChatService |
| `Music` | Background music control |

### 5. `Client.Character` modules

Iterates `ReplicatedStorage.Client.Character` and:

* calls `init()` on each;
* registers any `characterAdded`/`characterRemoving` callback;
* fans out `LocalPlayer.CharacterAdded` / `CharacterRemoving` to every
  registered callback (and runs once for the current character).

### 6. Server handshake

When `ClientDataLoaded` becomes true, fires
`Network.ClientData.ClientSignaledLoaded:FireServer()` so the server knows
this client is fully alive (used by gamepass checks and analytics).

## Adding a new client component

* **Tag-bound** (e.g. visual effect on every model with a given tag) → add
  `Client/Components/MyComponent.luau` exposing `tagAdded`/`tagRemoved`. Tag
  must match the file name.
* **Singleton client logic** → add `Client/Main/MyController.luau` exposing `init()`.
* **Music / chat / ambient** → `Client/Misc/MyModule.luau`.
* **Character-bound** (resets on death) → `Client/Character/MyModule.luau`
  exposing `init` and/or `characterAdded(character)` /
  `characterRemoving(character)`.
