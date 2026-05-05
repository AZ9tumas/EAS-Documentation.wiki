# UI — HUD Traits

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/Traits.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/Traits.luau)

Shows the *active* traits applied to brainrots on the local plot — driven
by `Data.Events` weathers that have `TriggersPlotsTrait = true`.

## Sources

* [`SyncedState.WeatherEvents`](Module-SyncedState) — the active weathers.

## Behaviour

* Re-renders one icon per active trait-causing weather, with a countdown to
  expiration.
* Hover tooltip explains the trait's gameplay effect.

## See also

* [Feature-Weather](Feature-Weather)
