# Feature — Mutations

Mutations are upgrades applied to an *existing brainrot* that increase its
tier (1 → 11). Higher tiers earn more cash and unlock a separate
[Index](DataComponent-DataIndex) entry.

## Tiers

Defined in `ReplicatedStorage.Data.MutationTier`. Each tier maps to:

* A coloured visual treatment (`Data.TextColors.Mutation`).
* A success-roll RNG entry per egg type (`Data.EggsMutation`).
* A skip-product price (`Data.MutationSkipPricing`).

## Network flow

```
Network.Plots.Mutate (C→S)
        │ DataPlots starts the cycle
        ▼
[Brainrot tagged MutatingModel; client highlight pulse]
        │ tick (server-timed)
        ▼
RNG roll using Data.EggsMutation[eggType][nextTier]
        ├── success → Brainrot.MutationTier += 1, RevealMutation
        └── fail    → MutateFail / ClientMutateFail
                            │
                            ▼
              KeepLostMutation product available
                            │
                            ▼
                    KeepLostMutationSuccess
```

## Skipping mutations

The player can spend Robux to **skip** a mutation roll, which guarantees the
upgrade. The product per tier is in `Data.MutationSkipPricing`. Skipping
products are listed in [PurchaseHandler-Products](PurchaseHandler-Products).

## High-tier flag

`GlobalSettings.HighTierMutationsAreOver = 5` controls which brainrots can
only be stolen via the **`Steal High-Tier Brainrot`** product (more
expensive). Tier > 5 = high-tier.

## UI

* Reveal animation: [Overlay-MutationReveal](UI-MutationReveal).
* New-tier celebration: [Overlay-NewMutation](UI-NewMutation).
* Mutation info modal: opened via `InterfaceTabUtil.openTab("MutationInfo")`
  — redirected to `playerGui.NewUI.Frames.Mutation`.

## See also

* [DataComponent-DataPlots](DataComponent-DataPlots) — server-side roll & validation.
* [`Data.MutationsInfo`](Module-Types) — tier metadata.
