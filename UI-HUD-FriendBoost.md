# UI — HUD Friend Boost

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/FriendBoost.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/FriendBoost.luau)

Shows the cash-multiplier bonus from
[Feature-FriendsInServer](Feature-FriendsInServer) (`+10 % per friend`).

## Behaviour

* Subscribes to `LocalPlayer:GetAttributeChangedSignal("FriendsInServer")`.
* Renders `+N% Cash` next to the friends icon.
* Hidden if the player has no friends in server.

## Common pitfalls

* Roblox's `GetFriendsAsync` can return slowly on join, so the boost may
  read 0 for the first few seconds — the UI hides until it's > 0.
