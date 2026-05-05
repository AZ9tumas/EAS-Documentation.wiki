# UI — HUD Settings Topbar

**File:** [`src/ReplicatedStorage/Client/Interface/UI/HUD/SettingsTopbar/init.luau`](../src/ReplicatedStorage/Client/Interface/UI/HUD/SettingsTopbar/init.luau)

The gear icon in the HUD topbar. Opens the **Settings** tab via
[InterfaceTabUtil](Module-InterfaceTabUtil).

## Behaviour

```lua
button.Activated:Connect(function()
    InterfaceTabUtil.openTab("Settings")
end)
```

The Settings tab itself is `playerGui.NewUI.Frames.Settings` — see
[UI-Settings](UI-Settings) and [DataComponent-DataSettings](DataComponent-DataSettings).
