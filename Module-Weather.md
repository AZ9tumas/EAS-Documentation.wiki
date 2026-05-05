# Module — Weather (class)

**File:** [`src/ServerStorage/Modules/Weather.luau`](../src/ServerStorage/Modules/Weather.luau)

Class that represents an active weather/event on the server. Used by:

* [`General/Weather.server.luau`](Feature-Weather) — the global ticker that
  starts new weathers.
* `BindableEvents.TriggerWeatherEvent` — used by the Golden Rain
  developer-product handler in [PurchaseHandler-Products](PurchaseHandler-Products).

## Lifecycle

```
Weather.new(name)
   │
   ▼  read Data.Events[name]
Inserts into ActiveWeathers
   │
   ▼  fires OnActivation(self)
Pushes into SyncedState.WeatherEvents
   │
   ▼  optional periodic trigger every TRIGGER_CHECK_INTERVAL (60s)
DataPlots.TriggerWeatherPlotsTrait(name) for every plot in range
   │
   ▼  after Duration seconds
fires OnDeactivation(self), removes from ActiveWeathers and SyncedState.
```

## Public API

| Method | Purpose |
| --- | --- |
| `Weather.new(name)` | Creates and starts a weather. Idempotent — does nothing if `name` is already active. |
| `Weather.GetActive()` | Returns the active weather table (used to render UI banners). |
| `Weather:Cancel()` | Forcibly stops a weather before its Duration expires. |

## Data source

Weather definitions live in `ReplicatedStorage.Data.Events`:

```luau
{
    [name] = {
        Frequency = 1200,         -- (used by the global ticker)
        Duration  = 90,
        Rarity    = 5,            -- weight for the random ticker
        OnActivation   = function(weather) ... end,
        OnDeactivation = function(weather) ... end,
        TriggersPlotsTrait = true, -- if true, calls DataPlots periodically
    },
}
```

## Common pitfalls

* `OnActivation`/`OnDeactivation` run on the same server — a weather is not
  cross-server; each shard rolls independently.
* The class is *not* listed in `DataComponents` because it's not per-player
  state. It's a server-global singleton-per-name.
* `:Cancel` does not refund anything granted during `OnActivation` —
  handlers are responsible for cleaning up their own side effects.
