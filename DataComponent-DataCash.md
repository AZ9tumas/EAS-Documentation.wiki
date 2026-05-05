# DataComponent — DataCash

**File:** [`src/ServerStorage/DataComponents/DataCash.luau`](../src/ServerStorage/DataComponents/DataCash.luau)

Owns the `Cash` profile key. The single point of entry for any cash-related
write — `DataPlots`, `DataCodes`, `DataGroupRewards`, `DataSpin`, the
seller, and most ProductPurchaseHandlers all funnel through here.

## Public API

| Function | Purpose |
| --- | --- |
| `DataCash.giveCash(player, amount, options?)` | Adds `amount * getCashMultiplier(player)` and pushes the atom |
| `DataCash.reduceCash(player, amount)` | Subtracts (no multiplier); silently no-ops if balance would go negative |
| `DataCash.setCash(player, amount)` | Hard set (used by tests / admin commands) |
| `DataCash.getCash(player)` | Pull-through read of `profileData.Cash` |
| `DataCash.getCashMultiplier(player)` | See below |

`giveCash` `options` support:

| Option | Default | Effect |
| --- | --- | --- |
| `not_affected_by_multiplier` | `false` | Disables `getCashMultiplier` |
| `silent` | `false` | Skips the `Success` notification + sound |

## Cash multiplier formula

```
multiplier = 1
multiplier += 0.1 * (FriendsInServer attribute)         -- 10% per friend
multiplier += 0.5  if VIP Status gamepass owned         -- +50%
multiplier += 2.0  if x2Cash attribute is truthy        -- x2 product

if Index Reader gamepass owned:
    multiplier *= GlobalSettings.IndexReaderMultiplier  -- (default 2)

return multiplier
```

* `FriendsInServer` is set by [Feature-FriendsInServer](Feature-FriendsInServer).
* `VIP Status` is granted by [PurchaseHandler-Gamepasses](PurchaseHandler-Gamepasses).
* `x2Cash` is the attribute set by `ProductPurchaseHandlers["x2 Cash (15m)"]`.

## Side effects

* On `giveCash`: fires `Network.PlaySounds.Success` (via the Notification
  system) and writes the new value to `clientData.Cash`.
* On `reduceCash`: writes the new value but does **not** play a sound.

## Common pitfalls

* `reduceCash` returns silently on insufficient funds. Always check
  beforehand if you need a UX message.
* The multiplier is *not* applied to OfflineCash accumulation in
  `DataPlots.TakeBrainrot` — that path computes its own multiplier per
  trait. Don't double-apply.
* Server-luck and other product attributes are *not* in the multiplier; they
  apply to luck and roll RNG, not cash.
