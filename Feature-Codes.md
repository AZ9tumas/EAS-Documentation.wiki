# Feature — Codes

Promotional code redemption. Codes are server-only — clients never see the
list.

## Sources

* **Definitions:** `ServerStorage.Info.Codes` — `{ [name] = { Reward = {Cash=N}, ExpiresAt = utc } }`
* **Server logic:** [DataComponent-DataCodes](DataComponent-DataCodes)
* **Client UI:** [UI-Codes](UI-Codes)

## Network

`Network.Codes.RedeemCode` — RemoteFunction returning:

| Return | Meaning |
| --- | --- |
| `nil` | Invalid code |
| `false` | Code expired |
| `true` | Already redeemed |
| `string` | Success message ("You got 50,000 cash!") |

## Pipeline

1. Client UI sends code.
2. Server checks existence in `Info.Codes`.
3. Validates `ExpiresAt` (0 = never).
4. Checks `profileData.RedeemedCodes[code]`.
5. Calls `DataCash.giveCash(player, reward.Cash, { not_affected_by_multiplier = true })`.
6. Marks the code redeemed and pushes the atom.

## Common pitfalls

* Code checks are case-sensitive.
* Multipliers are intentionally *not* applied — keep code rewards deterministic.
