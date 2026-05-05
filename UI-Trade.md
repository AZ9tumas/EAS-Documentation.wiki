# UI — Trade tabs

**Files:**
* [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Trade.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Trade.luau)
* [`src/ReplicatedStorage/Client/Interface/UI/Tabs/TradeList.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/TradeList.luau)
* [`src/ReplicatedStorage/Client/Interface/UI/Tabs/TradeRequest.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/TradeRequest.luau)

Three NewUI frames:

| Frame | Purpose |
| --- | --- |
| `NewUI.Frames.TradeList` | Shows online players + outgoing/incoming requests |
| `NewUI.Frames.Trade` | Active session with two offer ScrollingFrames + Search/Accept |
| `NewUI.Frames.TradeRequest` | Y/N modal for incoming requests |

## Behaviour

* `TradeList` clones a row template per online player (excluding self).
  Pressing **Trade** fires `Network.Trading.TradeRequest:FireServer(target)`.
* `TradeRequest` listens on `Network.Trading.TradeResponse` (S→C). Yes ⇒
  `TradeResponse:FireServer(true)`.
* `Trade` subscribes to `ClientData.TradeSession` (server-mirrored), renders
  both offers, and emits `TradeUpdate` / `TradeAccept` / `TradeCancel`.

## See also

* [Feature-Trading](Feature-Trading)
* [DataComponent-DataTrading](DataComponent-DataTrading)
