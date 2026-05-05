# Feature — Weather / Events

A global event system that periodically applies effects to plots and brainrots.

## Sources

* **Definitions:** `ReplicatedStorage.Data.Events`
* **Class:** [Module-Weather](Module-Weather)
* **Ticker:** [`ServerScriptService/General/Weather.server.luau`](../src/ServerScriptService/General/Weather.server.luau)
* **Replication:** [`SyncedState.WeatherEvents`](Module-SyncedState)
* **Per-plot trait dispatcher:** `DataPlots.TriggerWeatherPlotsTrait`

## Ticker

```lua
while true do
    local pick = pickByWeight(Data.Events.Events, "Rarity")  -- weighted random
    Weather.new(pick.Name)
    task.wait(pick.Frequency)
end
```

* `pick.Frequency` is the wait between *starts*, not durations — short
  weathers can stack.
* Multiple weathers can be active concurrently (different names).

## Per-plot triggers

If `Data.Events[name].TriggersPlotsTrait == true`, a 60 s loop calls
`DataPlots.TriggerWeatherPlotsTrait(name)` which iterates every active plot
and adds traits to the brainrots on-screen.

## Product-driven weather

The **Golden Rain** product fires `BindableEvents.TriggerWeatherEvent` with
name `"Golden Rain"`. The class is shared — the product just kicks off a
weather instance for `GlobalSettings.GoldenRainDuration` (15 min).

## Client UI

* Active weathers are rendered as a HUD banner driven by
  `SyncedState.WeatherEvents`.
* Some weathers have client-only VFX (configured via `OnActivation`'s side
  effect of writing into the synced state).
