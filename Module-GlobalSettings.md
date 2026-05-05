# Module — GlobalSettings

**File:** [`src/ReplicatedStorage/GlobalSettings.luau`](../src/ReplicatedStorage/GlobalSettings.luau)

Static gameplay constants that *might* need designer tweaking. No code logic
— just a table.

## Constants

| Field | Default | Notes |
| --- | --- | --- |
| `BreakSpinEveryTry` | `15` | After N free spins, the spin button breaks |
| `BreakForSeconds` | `30` | Cooldown after a break |
| `SpinCooldown` | `1` | Min seconds between paid spins |
| `EggFusionEnabled` | `true` | Toggles egg-fusion VFX on the dropper |
| `BackpackEggsLimit` | `15` | Max eggs in `Backpack.Eggs` |
| `BackpackHatchablesLimit` | `15` | Max brainrots in `Backpack.Brainrots` |
| `x2CashDuration` | `15 * 60` | Seconds for `x2Cash` boost product |
| `x2LuckDuration` | `15 * 60` | Seconds for `x2Luck` boost |
| `SuperSpeedDuration` | `15 * 60` | Seconds for `SuperSpeed` boost |
| `SuperSpeedMultiplier` | `2` | WalkSpeed multiplier under SuperSpeed |
| `GoldenRainDuration` | `15 * 60` | Used by the Golden Rain weather product |
| `SellerPricePercentage` | `50` | % of cps-rounded value paid by seller |
| `IndexReaderMultiplier` | `2` | Cash multiplier when Index Reader gamepass is owned |
| `OfflineEarningDuration` | `5 * 60 * 60` | Seconds of offline cash accumulated, before `OfflineEarningExtension` |
| `HighTierMutationsAreOver` | `5` | Tiers above this are flagged "high-tier" for the steal product gating |
| `SERVER_LUCK_DURATION` | `15 * 60` | Server-luck product duration |
| `SERVER_LUCK_MULTIPLIERS` | `{2, 4, 8}` | Indexed by tier |

## Rebirth & special items

* Brainrot upgrades like Index/Slots/Offline are not in this file — see
  [`Data.Rebirths`](Feature-Plots).

## Common pitfalls

* This file is **replicated**. The client reads it for UI labels and
  countdowns; the server reads it for actual time gates. Keep the two
  consistent — never branch on `RunService:IsServer()` here.
* Changing a duration mid-session affects only newly-applied boosts. Boosts
  that were already running keep their original end time.
