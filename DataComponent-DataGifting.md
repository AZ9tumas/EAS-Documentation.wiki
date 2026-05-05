# DataComponent — DataGifting

**File:** [`src/ServerStorage/DataComponents/DataGifting.luau`](../src/ServerStorage/DataComponents/DataGifting.luau)

Handles the **Gifting** flow — letting a player buy a gamepass or product
*for another player*. Implemented by setting a server-tracked
`GiftTarget` Roblox attribute on the buyer immediately before prompting the
purchase. The PurchaseHandler then reads the attribute and grants to the
target.

## Flow

```
1. UI sends Network.Gifting.SendGift(targetUserName, productName)
2. DataGifting validates target user exists, is online, and that gifting is
   not disabled by the target's settings.
3. PlayerAttributes.set(buyer, "GiftTarget", targetUserId)
4. Network.Purchases.promptProduct or promptGamepass is fired with the
   "Gifting | <Pass|Product> | <name>" key from Shared.Info.Products /
   Shared.Info.Gamepasses.
5. On purchase success, the matching Gifting PurchaseHandler reads
   GiftTarget and grants to that player. Profile field profileData.Donated
   is incremented by the price.
```

## Side effects

* Writes `profileData.Donated`.
* Sets / clears `PlayerAttributes.GiftTarget`.

## Common pitfalls

* `GiftTarget` must be cleared after a purchase (success or failure) to
  prevent the next un-gifted purchase from being routed to the wrong
  recipient. The handler does this on every grant.
* If the target leaves before the purchase completes, the receipt is
  retried later — the handler must check for `Players:GetPlayerByUserId`
  being non-nil before granting.
