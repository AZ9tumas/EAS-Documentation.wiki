# Feature — Trading

Player-to-player brainrot trading. See
[DataComponent-DataTrading](DataComponent-DataTrading) for server logic.

## UI

* `playerGui.NewUI.Frames.TradeList` — list of online players + active trade requests.
* `playerGui.NewUI.Frames.Trade` — open trade session: `YourOffer` /
  `OtherOffer` scrolling frames + `Search` + `Accept` / `Decline` buttons.
* `playerGui.NewUI.Frames.TradeRequest` — incoming-request modal (Yes / No).

Wire-up lives in [UI-Trade](UI-Trade).

## Network

| Remote | Direction | Payload |
| --- | --- | --- |
| `TradeRequest` | C→S | target player |
| `TradeResponse` | S→C, C→S | accepted/declined |
| `TradeUpdate` | C→S, S→C | full offer list (server-validated) |
| `TradeAccept` | C→S, S→C | accept-flag toggle |
| `TradeCancel` | C→S, S→C | cancel/leave |

## Settings gate

`Shared.Info.Settings.Trading` — toggling off causes the server to refuse
incoming `TradeRequest`s.

## Common pitfalls

* Mid-mutation brainrots are not transferable.
* If the partner leaves mid-trade, both parties get `TradeCancel` with a
  reason, and any pending offer is cleared.
* The UI must close itself on `TradeAccept` after both parties have agreed.
