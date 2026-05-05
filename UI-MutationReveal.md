# UI Overlay — Mutation Reveal

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Overlays/MutationReveal.luau`](../src/ReplicatedStorage/Client/Interface/UI/Overlays/MutationReveal.luau)

Plays the success animation when a mutation roll succeeds.

## Behaviour

* Listens on `Network.Plots.RevealMutation` (S→C with `{ brainrotId, newTier }`).
* Dims the screen, shows a centred card with the brainrot model and tier
  name, plays a particle effect.
* Auto-dismisses on click or after ~4 s.

## See also

* [Feature-Mutations](Feature-Mutations)
