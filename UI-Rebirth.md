# UI — Rebirth tab

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Rebirth.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Rebirth.luau)

The Rebirth screen at `playerGui.NewUI.Frames.Rebirths`. The opener uses
`InterfaceTabUtil.openTab("Rebirth")`, which is redirected to `Rebirths` via
`TAB_REDIRECTS`.

## Layout

* `Main` — list of rebirth tiers; each card shows requirement (cash) and
  reward (slots / luck / offline cap).
* `Top.Close` — closes the tab.

## Behaviour

* Re-renders on `ClientData.Cash` and `ClientData.Rebirths` changes.
* `Rebirth` button fires `Network.Plots.PerformRebirth:FireServer()`.
* Server response is a notification + `Rebirths` atom update; the UI then
  highlights the new tier.

## Server side

Validates cash >= requirement, deducts cash, increments
`profileData.Rebirths`, then calls `DataPlots.ExpandPlotFloors(player)`.
