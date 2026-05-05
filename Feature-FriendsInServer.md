# Feature — Friends in Server

**File:** [`src/ServerScriptService/General/FriendsInServer.server.luau`](../src/ServerScriptService/General/FriendsInServer.server.luau)

Computes how many of each player's Roblox friends are currently in the same
server, and writes the result to a Roblox Attribute on the player. Used by
[DataCash](DataComponent-DataCash) (`+10% cash per friend`) and by
[UI-HUD-FriendBoost](UI-HUD-FriendBoost) for display.

## Implementation

* On every `PlayerAdded` / `PlayerRemoving`, recomputes the count for
  *every* present player by intersecting `Players:GetFriendsAsync(userId)`
  pages with the live `Players:GetPlayers()` set.
* Writes `player:SetAttribute("FriendsInServer", n)` so both client and
  server see the same value.

## Common pitfalls

* `GetFriendsAsync` can yield long; the script wraps each call in `pcall`
  and treats failures as 0 friends in server.
* The boost is recomputed on join/leave only, not on attribute change. If
  someone leaves, the cash multiplier drops on the *next* `giveCash` call.
