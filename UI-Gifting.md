# UI — Gifting tab

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Gifting.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Gifting.luau)

Tab at `playerGui.NewUI.Frames.Gifting`. Lets the player gift gamepasses /
products to another player in-server.

## Behaviour

* `Main.PlayerList` — clones one row per online player (filterable by
  `Search`).
* Selecting a player + a product fires `Network.Gifting.SendGift:FireServer(targetUserName, productName)`.
* Server validates and triggers a Robux purchase prompt with the buyer's
  `GiftTarget` attribute set.

## See also

* [Feature-Gifting](Feature-Gifting)
* [DataComponent-DataGifting](DataComponent-DataGifting)
