# Feature — Gifting

Lets a player buy a gamepass or product **for another player** without
needing the recipient's input.

## Flow

```
Buyer opens Gifting UI -> selects target player + product
   │
   ▼
Network.Gifting.SendGift(targetUserName, productName)
   │
   ▼
DataGifting validates:
   * target is online
   * target's Trading/Gifting setting is on
   * the product/gamepass exists in Shared.Info.Products / Gamepasses
   │
   ▼
PlayerAttributes.set(buyer, "GiftTarget", targetUserId)
   │
   ▼
Network.Purchases.promptProduct or promptGamepass with the
"Gifting | <Pass|Product> | <Name>" key
   │
   ▼
On purchase success:
   PurchaseHandler reads GiftTarget,
   grants to that user,
   profileData.Donated += price,
   PlayerAttributes.GiftTarget cleared
```

## See also

* [DataComponent-DataGifting](DataComponent-DataGifting)
* [PurchaseHandler-Products](PurchaseHandler-Products)
* [UI-Gifting](UI-Gifting)
