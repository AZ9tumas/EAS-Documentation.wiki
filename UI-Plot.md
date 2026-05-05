# UI — Plot tab

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Plot.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Plot.luau)

The "Go to my plot" button. Teleports the player to their plot's `Spawn`
part with a short camera animation.

## Behaviour

* On Activated:
  * Reads `ClientData.Plot()` to find the assigned Base.
  * `character:PivotTo(plot.Floor1.Spawn.CFrame)`.
  * Uses `Camera.CameraType = Scriptable` and tweens to a fixed offset for
    ~0.5 s, then restores `Custom`.
* Hidden until `ClientData.Plot` is set.

## See also

* [Feature-Plots](Feature-Plots)
