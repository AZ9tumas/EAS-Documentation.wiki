# Feature — Eggs & Brainrots

## Egg definitions

Live in `ReplicatedStorage.Data.Eggs.<EggName>` as ModuleScripts that return
a config table:

| Field | Purpose |
| --- | --- |
| `DisplayName` | Pretty name shown in UI |
| `Rarity` | "Common" / "Rare" / "Epic" / "Legendary" / "Mythic" / "Exclusive" |
| `HatchTime` | Seconds for the slot to fully hatch |
| `Weight` | Roll weight when this egg is in the active pool |
| `Price` | Cash price for paid roll |
| `SkipProductId` | Developer product asset ID for the "skip hatch" prompt |
| `Items` | Pool of `{ Brainrot = name, Weight = number }` |

## Brainrot definitions

Live in `ReplicatedStorage.Data.Brainrots.<BrainrotName>`:

| Field | Purpose |
| --- | --- |
| `DisplayName` | Pretty name |
| `Rarity` | Same scale as eggs |
| `BaseCPS` | Base cash-per-second when fully hatched |
| `Weight` | Roll weight |

Mutation tiers extend the brainrot template — see [Feature-Mutations](Feature-Mutations).

## Backpack flow

* Eggs go into [`Backpack.Eggs`](DataComponent-DataBackpack), capped by
  `GlobalSettings.BackpackEggsLimit = 15`.
* Brainrots that are taken (rather than sold) go into `Backpack.Brainrots`,
  capped by `BackpackHatchablesLimit = 15`.

## Tools

For UI/world interaction the egg/brainrot models are **wrapped into Tools**
via `PlotUtil.ConvertEggModelToEggTool` / `ConvertBrainrotModelToBrainrotTool`
and parented under `ReplicatedStorage.Assets.EggTools`/`BrainrotTools`. The
character holds them while moving between dropper and slot.

## Pity

`ReplicatedStorage.Data.Pity` defines per-rarity pity counters: after N
unsuccessful rolls the next roll guarantees that rarity tier or higher. The
counters live on `PlotData.RollsInfo` per-plot.

## See also

* [DataComponent-DataPlots](DataComponent-DataPlots)
* [Module-PlotUtil](Module-PlotUtil)
