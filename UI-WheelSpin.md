# UI — Wheel Spin

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/WheelSpin.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/WheelSpin.luau)

Legacy-style fortune-wheel mini-game. UI lives at `playerGui.Tabs.WheelSpin`.

## Behaviour

* Bottom-row counters show `Spins` and `Free Spin` countdown
  (`ClientData.SpinsAvailable` and `ClientData.NextFreeSpinAt`).
* `Spin!` button calls `Network.Spin.SpinWheel:InvokeServer()` (a
  RemoteFunction), receives `{ index, prize }`, then animates the wheel to
  land on `index`.
* `BuySpins1` / `BuySpins3` buttons prompt the matching products.

## Server

[DataComponent-DataSpin](DataComponent-DataSpin) tracks spins and free-spin
cooldown. Possible prizes are server-defined (`Shared.Info.SpinPrizes`).
