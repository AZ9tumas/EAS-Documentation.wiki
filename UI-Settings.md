# UI — Settings tab

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Tabs/Settings.luau`](../src/ReplicatedStorage/Client/Interface/UI/Tabs/Settings.luau)

The Settings tab at `playerGui.NewUI.Frames.Settings`.

## Toggles

| Setting | Behaviour |
| --- | --- |
| `Trading` | Server refuses incoming `TradeRequest` when off |
| `Gifting` | Server refuses gifting attempts when off |
| `MutationVFX` | Local-only — disables `MutatingModel` highlight |
| `MusicEnabled` | Toggles `Misc.Music` background music |
| `LowGraphics` | Local-only — culls dropper VFX further |

## Behaviour

* Each toggle reads `ClientData.Settings[name]` and pushes
  `Network.Settings.SetSetting(name, value)` on change.
* Server validates `name` against `Shared.Info.Settings` keys and writes to
  `profileData.Settings`.

## See also

* [DataComponent-DataSettings](DataComponent-DataSettings)
