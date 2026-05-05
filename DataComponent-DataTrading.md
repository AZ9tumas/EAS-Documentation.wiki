# DataComponent — DataTrading

**File:** [`src/ServerStorage/DataComponents/DataTrading.luau`](../src/ServerStorage/DataComponents/DataTrading.luau)

Brainrot-for-brainrot trading between two players. Fully server-validated;
the client only proposes.

## State

| Field | Shape | Purpose |
| --- | --- | --- |
| `pendingRequests` | `{ [Player] = { from = Player, sentAt = number } }` | Inbound trade requests, 30 s TTL |
| `activeTrades` | `{ [Player] = { partner = Player, offer = { brainrotId }, accepted = bool } }` | Live trade sessions |

## Network events

| Remote | Direction | Purpose |
| --- | --- | --- |
| `Network.Trading.TradeRequest` | C→S | Client A requests a trade with player B |
| `Network.Trading.TradeResponse` | C→S, S→C | Player B accepts/declines; server fans the result back |
| `Network.Trading.TradeUpdate` | C→S, S→C | Either party adds/removes a brainrot from their offer; server validates and re-broadcasts the full offer |
| `Network.Trading.TradeAccept` | C→S, S→C | Either party flips their accept flag; once **both** are true, the server commits the trade |
| `Network.Trading.TradeCancel` | C→S, S→C | Either party cancels (or `playerRemoving` fires) |

## Commit step

When both players accept:

1. Re-validate that every offered brainrotId is still in the offerer's `Backpack.Brainrots` or on a slot.
2. Re-validate the trading partner is still alive on the server.
3. Move every brainrot atomically: remove from sender, append to receiver's
   `Backpack.Brainrots`, re-write atoms.
4. Fire `TradeAccept` on both clients with the final state so UIs can close.

## Lifecycle

* `playerRemoving` cleans pending and active trades for that player; the
  partner gets a `TradeCancel` event with reason `"PartnerLeft"`.

## Common pitfalls

* The `Trading` setting (`Shared.Info.Settings.Trading`) is enforced server-
  side — `TradeRequest` is rejected if the target has trading disabled.
* The 30 s TTL is enforced lazily — old entries are pruned when a new request
  comes in. Don't rely on cleanup happening exactly at 30 s.
* Brainrots that are mid-mutation (`IsMutating = true`) are not transferable.
