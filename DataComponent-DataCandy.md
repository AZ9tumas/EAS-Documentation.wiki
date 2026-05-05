# DataComponent — DataCandy

**File:** [`src/ServerStorage/DataComponents/DataCandy.luau`](../src/ServerStorage/DataComponents/DataCandy.luau)

Same shape as [DataCash](DataComponent-DataCash) but for the secondary
`Candy` currency. Awarded by event drops, the wheel-spin "Candies" slot, and
some seasonal codes.

## Public API

| Function | Purpose |
| --- | --- |
| `DataCandy.giveCandy(player, amount)` | Adds candy with `getCandyMultiplier` |
| `DataCandy.reduceCandy(player, amount)` | Subtract (no multiplier) |
| `DataCandy.setCandy(player, amount)` | Hard set |
| `DataCandy.getCandy(player)` | Read |
| `DataCandy.getCandyMultiplier(player)` | `1 + 0.1 * FriendsInServer` only — no VIP, no Index Reader, no x2 product |

## Common pitfalls

* Candy does **not** participate in the IndexReader multiplier. Treat the
  two currencies independently.
* No `silent` option in `giveCandy` — every grant fires a Success
  notification.
