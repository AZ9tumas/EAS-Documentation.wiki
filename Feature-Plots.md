# Feature — Plots & Floors

The plot tycoon is the core of the game. Each player owns one **plot** with
multiple **floors**, each floor has a fixed grid of **slots**, and the plot's
**dropper** generates **eggs** that the player picks up, places on slots, and
hatches into **brainrots**.

## Sources

* **Server logic:** [DataComponent-DataPlots](DataComponent-DataPlots)
* **Shared util:** [Module-PlotUtil](Module-PlotUtil)
* **Workspace prefab:** `workspace.Bases.Base*` (one per plot)
* **Asset prefab:** `ReplicatedStorage.BaseSamples.Floor1.Dropper`
* **Static config:** `ReplicatedStorage.Data.Eggs.*`,
  `ReplicatedStorage.Data.Brainrots`, `ReplicatedStorage.Data.Pity`,
  `ReplicatedStorage.Data.Rebirths`
* **Client UI:** [UI-Plot](UI-Plot)

## Workspace shape

```
workspace
└── Bases/
    ├── Base1/
    │   ├── Floor1/
    │   │   ├── Spawn (BasePart)               -- player teleports here
    │   │   ├── Architecture/
    │   │   │   └── BackSurface (BasePart with SurfaceGui showing owner)
    │   │   ├── Dropper/
    │   │   │   ├── Eggs/                      -- pillar mounts (PillarN)
    │   │   │   ├── Effects/
    │   │   │   │   └── EggsFusion (Folder)    -- detached on init
    │   │   │   ├── SpinScreen (SurfaceGui)
    │   │   │   └── Button  (BasePart + ProximityPrompt)
    │   │   ├── GroupChestPart (BasePart)
    │   │   └── (more architectural parts)
    │   ├── Floor2 / Floor3 / …                 -- unlocked via rebirth
    │   └── …
    ├── Base2/  Base3/  Base4/  …               -- one per concurrent player
```

`DataPlots` caches every `Floor*` model + its `Dropper`, detaches the
`EggsFusion` effects on init (re-parented during fusion), and parents an
**owner-name TextLabel** to `Architecture.BackSurface.SurfaceGui.TextLabel`.

## Player → plot lifecycle

```
Player joins → DataPlots.AssignPlot
                  │
                  ▼
        Picks first free plot in PlotModels
                  │
                  ▼
        ClientData.Plot = plot      (Charm atom)
                  │
                  ▼
        ExpandPlotFloors(player)   -- shows N floors based on Rebirths
                  │
                  ▼
        Spawn + camera animation   -- triggered by UI-Plot
                  │
                  ▼
        EnableSpin(player)
```

## Egg → brainrot pipeline

```
[Dropper.Button activated]
        │ EggRoll
        ▼
[Roll RNG (PlotUtil.EggsData / Pity / EggLuck) → eggs spawned on pillars]
        │ player picks egg by walking up to pillar
        ▼
[Egg added to Backpack.Eggs]
        │ player drags egg from backpack onto a slot (PlaceAtSlot)
        ▼
[Slot.Placement set, hatch timer starts]
        │ tick … or SkipEggHatch (Robux)
        ▼
[HatchEgg → Brainrot model spawned, Index updated, EggHatchVFX]
        │ optional Mutate
        ▼
[Brainrot generates cps, optional steal events]
        │ TakeBrainrot (sell or backpack)
        ▼
[Slot back to free]
```

## Floors and rebirth

* Each rebirth tier (in `Data.Rebirths`) grants `+N slots`,
  `+M minutes offline cap`, and `+L%` luck.
* `DataPlots.ExpandPlotFloors(player)` re-clones `Floor*` models to match
  the player's current `Rebirths` index.

## See also

* [Feature-EggsAndBrainrots](Feature-EggsAndBrainrots)
* [Feature-PlotSpin](Feature-PlotSpin)
* [Feature-Stealing](Feature-Stealing)
* [Feature-Mutations](Feature-Mutations)
