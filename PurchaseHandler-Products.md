# Purchase Handlers — Developer Products

**File:** [`src/ServerStorage/PurchaseHandlers/ProductPurchaseHandlers.luau`](../src/ServerStorage/PurchaseHandlers/ProductPurchaseHandlers.luau)

Per-developer-product grant logic. Looked up by name from
[DataDeveloperProducts](DataComponent-DataDeveloperProducts).

## Categories

### Single-shot effects

| Product | Effect |
| --- | --- |
| `Golden Rain` | Fires `BindableEvents.TriggerWeatherEvent` with name `"Golden Rain"` — see [Module-Weather](Module-Weather) |
| `Keep Lost Mutation` | Calls `DataPlots.KeepLostMutation` for the most recent failed mutation |
| `Steal Brainrot` / `Steal High-Tier Brainrot` | Eligible-target steal; high-tier variant requires brainrot tier > `GlobalSettings.HighTierMutationsAreOver` |
| `Exclusive Block` | `DataPlots.GiveExclusiveEgg(player)` |
| `Instant Legendary Block` / `Instant Mythic Block` | Skip directly to a hatched legendary/mythic brainrot |
| `Repair Button` | Resets `PlotData.SpinInfo.IsBroken = false`, clears `UnlocksAt` |
| `BuyVIPSlot` | Adds an extra slot to the active floor |

### Boost products (timed via `GlobalSettings.*Duration`)

| Product | Attribute set | Read by |
| --- | --- | --- |
| `x2 Cash (15m)` | `x2Cash` | `DataCash.getCashMultiplier` |
| `x2 Luck (15m)` | `x2Luck` | `PlotUtil.GetExtraLuckMulti` |
| `Super Speed` | `SuperSpeed` | Walk-speed override on `characterAdded` |

### Server-luck products

| Product | Multiplier (`GlobalSettings.SERVER_LUCK_MULTIPLIERS`) |
| --- | --- |
| `Server Luck T1` | 2× |
| `Server Luck T2` | 4× |
| `Server Luck T3` | 8× |

### Mutation skips (`Skip Mutation N`) and Hatch skips

| Product | Effect |
| --- | --- |
| `Skip Mutation Common`/`Rare`/`Epic`/`Legendary`/`Mythic`/`Exclusive` | Calls `DataPlots.SkipMutation` for the corresponding tier |
| `Skip {Common/Rare/Epic/Legendary/Mythic/Exclusive} Hatch` | Calls `DataPlots.SkipEggHatch` |

### Spin / wheel products

| Product | Effect |
| --- | --- |
| `1 Spin` / `3 Spins` | Calls `DataSpin.giveSpins(player, 1\|3)` |

### Gifting variants

`Gifting | <Pass\|Product> | <Name>` products read `PlayerAttributes.GiftTarget` (set by
[DataComponent-DataGifting](DataComponent-DataGifting)) and route the grant
to the target player while attributing the spend to the buyer.

## Common pitfalls

* All handlers run inside `purchaseIdCheckAsync` — they're idempotent on
  the receipt level, but their *effects* (e.g. weather, attribute set) run
  exactly once per receipt.
* The `Gift Target` is cleared after every grant — failed grants must clear
  it explicitly to avoid leaking targets across purchases.
* `RobuxSpent` is incremented before the handler runs; if the handler
  throws, the purchase is still recorded.
