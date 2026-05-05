# UI — Codes

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Codes.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Codes.luau)

The Codes tab at `playerGui.NewUI.Frames.Codes`.

## Behaviour

* `Main.Input` — text box for the code.
* `Main.Submit` — calls `Network.Codes.RedeemCode:InvokeServer(text)` and
  shows the response as a notification.
* Disables the Submit button while a request is in flight.

## See also

* [Feature-Codes](Feature-Codes)
* [DataComponent-DataCodes](DataComponent-DataCodes)
