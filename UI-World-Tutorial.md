# UI World — Tutorial

**File:** [`src/ReplicatedStorage/Client/Interface/UI/World/Tutorial.luau`](../src/ReplicatedStorage/Client/Interface/UI/World/Tutorial.luau)

The arrow + helper-text overlay rendered in 3D space pointing at the next
tutorial target (dropper button, slot, sell area, etc.).

## Behaviour

* Subscribes to [`ClientData.TutorialStep`](Module-ClientData).
* For each step, looks up the target part on the player's plot (e.g.
  `plot.Floor1.Dropper.Button`) and pivots a BillboardGui arrow above it.
* Sends `Network.Tutorial.CompleteStep` when the player satisfies the step
  trigger (e.g. presses the button).

## See also

* [Feature-Tutorial](Feature-Tutorial)
