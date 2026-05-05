# DataComponent — DataSettings

**File:** [`src/ServerStorage/DataComponents/DataSettings.luau`](../src/ServerStorage/DataComponents/DataSettings.luau)

Owns the `Settings` profile key. Validates and persists user settings.

## Settings catalogue

Defined in [`Shared.Info.Settings`](Module-Types):

| Setting | Type | Notes |
| --- | --- | --- |
| `Music` | Toggle (bool) + Number (volume) | Enabled, Volume |
| `SFX` | Toggle + Number | |
| `GFX` | Number tier | 1..4 |
| `Trading` | Toggle | If false, blocks `Network.Trading.TradeRequest` |
| `Vibration` | Toggle | Mobile haptics |

The exact shape per setting is determined by the `Type` field in
`Shared.Types.Settings`.

## Public API

| Function | Purpose |
| --- | --- |
| `DataSettings.updateSettings(player, deltaTable)` | Validates each key against `Shared.Info.Settings`'s schema and writes the resulting merged table back to the profile + atom |
| `DataSettings.OnSettingUpdated` | `Signal<player, settingName, newValue>` |

## Network

`Network.Settings.ClientUpdateSettings` (C→S) — receives a partial update
table.

## Side effects

* Pushes `clientData.Settings` after every successful update.
* `OnSettingUpdated` is consumed by:
  * `Music` Misc module — adjusts the SoundService volume.
  * `Trading` setting — DataTrading reads it on each request.
  * Various HUD UIs that re-render on toggle.

## Common pitfalls

* The validator silently drops unknown keys. If a new setting is added,
  remember to update both `Shared.Info.Settings` *and* `Shared.Types.Settings`.
* Default values come from `Shared.Info.Settings` — they're applied at
  reconciliation by PlayerDataStore.
