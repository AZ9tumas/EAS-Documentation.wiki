# UI — HUD Cash

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/Cash.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/Cash.luau)

Renders the local player's `Cash` value in the HUD and the rising `+/-$N`
labels that pop up on every cash change.

## Behaviour

* Subscribes to [`ClientData.Cash`](Module-ClientData) and updates
  `playerGui.HUD.Buttons.LeftIcons.Cash.Amount.Text` with comma-formatted
  numbers (`123,456`).
* On cash *delta*, clones a `+$N` / `-$N` TextLabel (template under the same
  frame), tweens it upward and fades it out over ~1 s.
* Negative deltas use a red colour, positives use green.

## Common pitfalls

* If multiple deltas land in the same frame, they share Y space — labels
  stack via a small per-spawn offset.
