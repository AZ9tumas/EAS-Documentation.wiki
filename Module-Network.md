# Module — Network

**File:** [`src/ReplicatedStorage/Network.luau`](../src/ReplicatedStorage/Network.luau)

`Network` is the typed RemoteEvent / RemoteFunction registry. Every remote in
the game is declared here once. There are **no** `Instance.new("RemoteEvent")`
calls anywhere else in the source tree — adding a new remote means editing
this file.

```lua
local Network = require(ReplicatedStorage.Network)
Network.Notifications.Success:FireClient(player, "Cash awarded!")
Network.Plots.EggRoll:FireServer()
local price = Network.Seller.SellEggs:InvokeServer(eggId)
```

## How it works

* The module shape is a nested table whose leaves are `TypedRemote.new(name, type, returnType)`
  values.
* `TypedRemote` (in `Shared.Classes.TypedRemote`) lazily creates the actual
  `RemoteEvent`/`RemoteFunction` under
  `ReplicatedStorage.RemoteEventsContainer`/`RemoteFunctionsContainer` and
  routes calls through a thin Promise-aware wrapper. The interface mirrors
  Roblox's own (`FireServer`, `FireClient`, `InvokeServer`, etc.).
* Any `?` in the type strings means optional. Type checking is informational
  only at runtime — the wrapper does not enforce types.

## Top-level groups

| Group | Purpose | Server→Client | Client→Server |
| --- | --- | --- | --- |
| `Notifications` | Toasts (`Success`, `Info`, `Warning`, `Error`) | ✓ | – |
| `PlaySounds` | Server can play a sound on a client | ✓ | – |
| `Chat` | `DisplayChatMessage` server-broadcast lines | ✓ | – |
| `Overlay` | `Show`, `Hide` overlays (loading, transitions) | ✓ | – |
| `Tutorial` | Tutorial step events | ✓ | ✓ |
| `Spin` | Wheel-spin (RemoteFunction `SpinWheel`) | – | ✓ |
| `ClientData` | `Sync` (CharmSync payloads), `ClientSignaledLoaded` | ✓ | ✓ |
| `State` | `Sync`, `Request` for `SyncedState` (global atoms) | ✓ | ✓ |
| `Plots` | All plot interactions — see below | mixed | mixed |
| `Seller` | RemoteFunctions: `SellBrainrots`, `SellEggs`, `CheckValue`, `SellHandItem` | – | ✓ |
| `Trading` | `TradeRequest`, `TradeResponse`, `TradeUpdate`, `TradeAccept`, `TradeCancel` | mixed | mixed |
| `Codes` | RemoteFunction `RedeemCode` | – | ✓ |
| `DailyRewards` | `Claim` | – | ✓ |
| `GroupRewards` | `Claimed` | – | ✓ |
| `Gifting` | Open-overlay + send | mixed | mixed |
| `Purchases` | `promptProduct`, `promptGamepass` | mixed | mixed |
| `Prompts` | Favourite-prompt placeholder | mixed | mixed |
| `Settings` | `ClientUpdateSettings` | – | ✓ |

## `Network.Plots` reference

| Remote | Direction | Used by |
| --- | --- | --- |
| `BuySlot` | C→S | DataPlots — buy a new slot on the active floor |
| `EggRoll` / `BuyEggRoll` | C→S | DataPlots — free / paid spins |
| `PlaceAtSlot` | C→S | DataPlots — place egg from backpack onto a slot |
| `HatchEgg` / `SkipEggHatch` | C→S | DataPlots — manual hatch / Robux skip |
| `Mutate` / `RevealMutation` / `SkipMutation` | C→S | DataPlots — mutation pipeline |
| `TakeBrainrot` | C→S | DataPlots — pick up a finished brainrot |
| `Rebirth` | C→S | DataPlots — perform rebirth |
| `StealBrainrot` | C→S | DataPlots — steal another player's slot |
| `KeepLostMutationSuccess` | S→C | DataPlots — push UI update on saved mutation |
| `MutateFail` / `ClientMutateFail` | S→C | DataPlots — UI on failed mutation |
| `EggHatchVFX` | S→C | DataPlots — fire visual hatch effect |

## `Network.Seller` (RemoteFunctions)

* `SellBrainrots` — sells *all* brainrots in the backpack (returns total cash).
* `SellEggs` — sells all eggs.
* `SellHandItem` — sells the currently-held tool.
* `CheckValue` — pure read (no side effect) for the seller billboard preview.

## Common pitfalls

* `TypedRemote` is **not** a security wrapper. Always validate inputs server-side.
* The `RemoteEventsContainer` / `RemoteFunctionsContainer` folders are
  populated lazily when a remote is first referenced. Do not iterate them
  manually — read this module instead.
* Chat (TextChatService) is the canonical chat — `Network.Chat.DisplayChatMessage`
  is for server-broadcasted system messages only.
