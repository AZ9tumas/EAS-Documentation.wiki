# Module — PlotUtil

**File:** [`src/ReplicatedStorage/Shared/Game/PlotUtil/init.luau`](../src/ReplicatedStorage/Shared/Game/PlotUtil/init.luau)

`PlotUtil` is the **shared** utility used by both
[DataPlots](DataComponent-DataPlots) (server) and
[UI-Plot](UI-Plot) / EggModel client component (client). It owns plot model
manipulation that does not need server authority — billboard text, tool
conversions, dropper button presentation, spin screen, weather VFX hooks.

## Cached lookups

On require it builds:

| Cache | Source | Used for |
| --- | --- | --- |
| `EggsData` | `ReplicatedStorage.Data.Eggs.*` | Per-egg config (DisplayName, Rarity, HatchTime, Weight, Price, SkipProductId) |
| `EggChances` | Sum of weights per egg pool | Egg roll RNG |
| `ProductsInfo` | `Shared.Info.Products` | Pre-resolves price labels |
| `EggInfoUI` / `HatchableInfoUI` | `Assets.Interface.BillboardGui.InfoUI` / similar | Shared billboard templates |

## Public API (selected — the file is large)

### Tool conversion

| Function | Side | Purpose |
| --- | --- | --- |
| `ConvertEggModelToEggTool(model)` | both | Wraps an `Eggs/<Name>` model into a `Tool` whose Handle is the egg model |
| `ConvertBrainrotModelToBrainrotTool(model)` | both | Same for brainrots |
| `ConvertEggModelToRoll(eggModel, pillarPart)` | server | Mutates a roll-eggs model into a pillar-mounted display |
| `RemoveEggFromPillar(plot, pillarIndex)` | server | Cleans up a pillar |

### Plot inspection

| Function | Purpose |
| --- | --- |
| `getEggPillars(plot)` | Returns the ordered list of pillar parts on the dropper |
| `getPlotDropper(plot)` | Returns `Floor1.Dropper` |
| `getDropperSpinScreen(plot)` | Returns the SurfaceGui where countdown / cost is shown |
| `getDropperButton(plot)` | Returns the BasePart that triggers a spin |
| `getEggInfoUI(billboardGui, ...)` | Re-skins the shared egg-info billboard |

### Client lifecycle

| Function | Purpose |
| --- | --- |
| `initClientPlot(plot)` | Called when `ClientData.Plot` first becomes non-nil; binds local listeners and renders the floor |
| `UpdateClientPlotData(plotData)` | Called when `ClientData.PlotData` changes — re-renders slots, hatchables, accumulators |
| `SetClientSpin(plot)` | Updates the dropper button / countdown / cost text from `PlotData.SpinInfo` |

### Misc

| Function | Purpose |
| --- | --- |
| `GetExtraLuckMulti(player)` | Aggregates `EggLuck` profile field, traits, and active server-luck |
| `setEggPriceInfoUI(eggModel)` | Pre-renders the cost line on egg billboards |
| `ButtonRatelimit` | Constant rate-limit value (~100ms) used on plot-button remotes |

## Common pitfalls

* `PlotUtil` is **not** a singleton state holder. Per-plot caches live inside
  `DataPlots` on the server and inside `ClientData.PlotData` on the client.
  Don't add per-player state here.
* `initClientPlot` may run **multiple times** in a session if a plot is
  re-assigned (e.g. on rejoin). It must be idempotent — destroy any prior
  Trove before recreating.
* Server callers must never use the client-only methods (`initClientPlot`
  etc.). They will yield on `playerGui` lookups.
