# UI — HUD Boosts

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/BoostsUI.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/BoostsUI.luau)

Renders the row of timed-boost icons in the HUD (e.g. `x2 Cash`, `x2 Luck`,
`Super Speed`, `Magic Shield`, server-luck tier).

## Sources

* `PlayerAttributes` — `x2CashUntil`, `x2LuckUntil`, `SuperSpeedUntil`,
  `MagicShieldUntil`. See [Module-PlayerAttributes](Module-PlayerAttributes).
* `SyncedState.ServerLuckMultiplier` — global server boost.

## Behaviour

* On each attribute change, re-renders the icon row.
* Each icon shows a tooltip on hover and a countdown text (mm:ss).
* Icons are removed when their `Until` attribute is `<= getUTCtime()`.

## Common pitfalls

* Server-clock drift can cause the countdown to briefly read `00:00` before
  the attribute clears. The UI hides the icon as soon as the time goes
  negative regardless of whether the server has cleared the attribute yet.
