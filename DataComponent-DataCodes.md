# DataComponent — DataCodes

**File:** [`src/ServerStorage/DataComponents/DataCodes.luau`](../src/ServerStorage/DataComponents/DataCodes.luau)

Owns the `RedeemedCodes` profile key (`{ [code] = true }`). Implements the
`Network.Codes.RedeemCode` RemoteFunction.

## Code definitions

* Live in [`ServerStorage.Info.Codes.luau`](Feature-Codes) — server-only,
  never replicated.
* Each entry has `Reward = { Cash = N }` (other reward types can be added).
* Codes can have an `ExpiresAt` UTC timestamp; `0` means never expires.

## Public API

| Function | Returns | Purpose |
| --- | --- | --- |
| `DataCodes.redeemCode(player, codeName)` | `nil \| false \| true \| string` | nil = invalid; false = expired; true = already redeemed; string = success message |

## Network

```lua
Network.Codes.RedeemCode.OnServerInvoke = function(player, codeName)
    return DataCodes.redeemCode(player, codeName)
end
```

## Side effects

* Calls `DataCash.giveCash(player, reward.Cash, { not_affected_by_multiplier = true })`.
* Sets `profileData.RedeemedCodes[codeName] = true`.

## Common pitfalls

* Codes are case-sensitive. Pass the value exactly as it appears in
  `Info.Codes`.
* Multipliers are *not* applied to code rewards (the `not_affected_by_multiplier`
  flag) — this is by design so the rewards stay deterministic.
