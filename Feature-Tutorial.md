# Feature — Tutorial

A multi-step onboarding flow that guides new players through their first
spin / hatch / mutation.

## Profile fields

| Key | Default | Purpose |
| --- | --- | --- |
| `HasCompletedTutorial` | `false` | Final flag |
| `TutorialStep` | `1` | Current step index |

## Network

`Network.Tutorial.*` — events for step advance / completion. Specifically:

* `Network.Tutorial.AdvanceStep` (S→C) — server pushes the next step number.
* `Network.Tutorial.CompleteStep` (C→S) — client signals it has met a step's
  requirement.

## UI

UI lives at `playerGui.HUD.Tutorial` (a left-anchored arrow + helper text)
and is driven by a Tutorial controller (under `Interface/UI`). The
controller subscribes to `ClientData.TutorialStep` and re-renders.

## Common pitfalls

* Resetting tutorial during testing means clearing both
  `HasCompletedTutorial = false` and `TutorialStep = 1`.
* The arrow targets are looked up by name on the player's Plot model — they
  must exist after `ExpandPlotFloors` runs.
