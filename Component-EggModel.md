# Component — EggModel (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/EggModel.luau`](../src/ReplicatedStorage/Client/Components/EggModel.luau)

CollectionService tag handler for any egg model that should bob, glow, and
spawn the `SpawnEgg` particle on first appearance. Tag = `EggModel`.

## Behaviour

* `tagAdded(model)` — applies a small spring-driven drop animation
  (descending to its rest CFrame) and emits the `SpawnEgg` particle once.
* Continuously bobs on a sine cycle while the player's character is within
  `EFFECT_CULL_DISTANCE = 100` studs. Outside that range, the bob loop is
  paused for performance.
* `tagRemoved(model)` — disposes per-instance Trove (disconnects loop, hides
  particle).

## Usage

Server-side `DataPlots` adds the tag to roll eggs (on the dropper pillars) and
to in-flight egg display models. Tutorial code adds it to the demo egg.

## Common pitfalls

* The cull distance is a single constant — extending the dropper area
  requires raising it.
