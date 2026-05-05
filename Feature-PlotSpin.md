# Feature — Plot Spin (Roll)

The plot's **dropper button** is the main "currency sink" — pressing it costs
cash (or Robux for paid rolls) and spawns eggs on the dropper pillars.

## Mechanics

* Free spin cooldown: `GlobalSettings.SpinCooldown = 1` second.
* After `BreakSpinEveryTry = 15` consecutive free spins the button "breaks"
  and `SpinInfo.IsBroken = true` for `BreakForSeconds = 30`.
* Owners of `Unbreakable Button` gamepass skip the break entirely.
* Repair early via the **`Repair Button`** developer product.

## Server functions

| Function | Purpose |
| --- | --- |
| `DataPlots.EnableSpin(player)` | Wires the ProximityPrompt / Activated event on the dropper button |
| `DataPlots.UpdatePlayerSpinInfo(player)` | Pushes `PlotData.SpinInfo` to the atom |
| `DataPlots.EggRoll(player, isPaid)` | Runs the actual roll |

## UI

* `PlotUtil.SetClientSpin(plot)` updates the dropper's
  `SurfaceGui.SpinScreen` text — current cost, cooldown, broken state.
* `Network.Plots.BuyEggRoll` is the paid-spin remote (used by the "Buy Spin"
  button on the dropper UI).

## See also

* [DataComponent-DataPlots](DataComponent-DataPlots)
* [Module-PlotUtil](Module-PlotUtil)
