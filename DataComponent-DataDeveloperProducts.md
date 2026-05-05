# DataComponent — DataDeveloperProducts

**File:** [`src/ServerStorage/DataComponents/DataDeveloperProducts.luau`](../src/ServerStorage/DataComponents/DataDeveloperProducts.luau)

Implements `MarketplaceService.ProcessReceipt` for every developer product in
the game. The single funnel for grant logic and `RobuxSpent` accounting.

## How it works

```lua
MarketplaceService.ProcessReceipt = function(receipt)
    local player = Players:GetPlayerByUserId(receipt.PlayerId)
    if not player then
        return Enum.ProductPurchaseDecision.NotProcessedYet
    end

    return DataHandler.purchaseIdCheckAsync(player, receipt.PurchaseId, function(profileData, clientData)
        local productName = ProductIdToName[receipt.ProductId]
        if not productName then return end

        local handler = PurchaseHandlers.ProductPurchaseHandlers[productName]
        if not handler then return end

        profileData.RobuxSpent += getProductStaticPrice(receipt.ProductId)
        clientData.RobuxSpent(profileData.RobuxSpent)

        handler(player, profileData, clientData)
    end)
end
```

`purchaseIdCheckAsync` deduplicates via the profile's `PurchaseIdCache`.

## Mapping table

`ProductIdToName` is built once at module load by inverting
`Shared.Info.Products` (which is `{ [name] = assetId }`). New products only
need to be added to `Info.Products` and `PurchaseHandlers.ProductPurchaseHandlers`.

## See also

* [PurchaseHandler-Products](PurchaseHandler-Products) — the per-product
  grant table.
* [Module-DataHandler](Module-DataHandler) — `purchaseIdCheckAsync` semantics.
