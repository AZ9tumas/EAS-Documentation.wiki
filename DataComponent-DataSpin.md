# DataComponent — DataSpin

**File:** [`src/ServerStorage/DataComponents/DataSpin.luau`](../src/ServerStorage/DataComponents/DataSpin.luau)

Wheel-spin currency and randomizer. Distinct from `DataPlots`'s **plot
spin** (the dropper button).

## Profile keys

| Key | Purpose |
| --- | --- |
| `Spins` | Number of paid spins available |
| `NextSpinAt` | UTC at which the next free spin unlocks (`+30 min`) |

## Public API

| Function | Purpose |
| --- | --- |
| `DataSpin.spinWheel(player)` | Performs one spin, returns the awarded slot |
| `DataSpin.giveSpins(player, count)` | Adds spins to the profile |

## Free vs paid spins

* If `getUTCtime() >= NextSpinAt`, the spin is free; `NextSpinAt` is reset
  to `now + NextFreeSpinTimeAfter` (30 min).
* Otherwise `Spins` must be `>= 1`; one is consumed.

## Awards

`Data.Wheel` defines the slot table. `Libraries.Rng` is used to roll based on
the per-slot weight. Current slots include:

* `30000 Cash`
* `+1000 Candies`
* `Arcane Block` egg
* `King Block` egg
* `SIX SIX SIX` brainrot

## Network

`Network.Spin.SpinWheel` is a **RemoteFunction** (the client awaits the
result for animation purposes).

## See also

* [UI-WheelSpin](UI-WheelSpin) — the spinning-wheel UI.
* `Data.Wheel` — slot definitions.
