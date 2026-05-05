# UI Overlay — New Mutation Tier

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Overlays/NewMutation.luau`](../src/ReplicatedStorage/Client/Interface/UI/Overlays/NewMutation.luau)

Played the *first* time the player ever achieves a given mutation tier.

## Behaviour

* Listens on `Network.Plots.NewMutationTier` (S→C with `{ tier }`).
* Server fires this only when the new tier is not already in `Index[brainrot]`'s bitmask.
* Plays a more elaborate version of the [MutationReveal](UI-MutationReveal)
  animation with a "First Discovery!" badge.

## See also

* [DataComponent-DataIndex](DataComponent-DataIndex)
