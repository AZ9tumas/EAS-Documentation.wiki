# UI — Index tab

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Index.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Index.luau)

The "collection book" of every brainrot the player has ever owned — at any
mutation tier.

## Layout

* `playerGui.NewUI.Frames.Index`
* `Main.ScrollingFrame` — one card per brainrot.
* Mutation tier badges are hidden until the player has discovered each tier.

## Sources

* [`ClientData.Index`](Module-ClientData) — `[brainrotName] = bitmask of tiers`.
* `Data.Brainrots` / `Data.MutationTier` — display info.

## Behaviour

* Re-renders on `ClientData.Index` change (subscribe via Charm).
* Hover preview shows a 3D model spin (cloned from `Assets.Models.Brainrots[name]`).

## See also

* [Feature-EggsAndBrainrots](Feature-EggsAndBrainrots)
* [DataComponent-DataIndex](DataComponent-DataIndex)
