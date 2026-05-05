# Module — Types

**File:** [`src/ReplicatedStorage/Shared/Types.luau`](../src/ReplicatedStorage/Shared/Types.luau)

Central Luau type definitions. Used by both server and client modules. This
is the schema reference for nested profile values.

## Top-level types

### `Slot`

```luau
{
    Placement: { CFrame: CFrame } | nil,
    Cash: number,           -- accumulated cash on this slot
    OfflineCash: number,    -- frozen offline accumulator
}
```

### `FloorData`

```luau
{
    [SlotIndex: number]: Slot,
}
```

### `PlotData`

```luau
{
    Floors: { [floorIndex: number]: FloorData },
    SpinInfo: {
        IsBroken: boolean,
        UnlocksAt: number,             -- UTC
        TimesSpun: number,
    },
    RollsInfo: {
        [pillarIndex: number]: { Egg: string, Cost: number, ... },
    },
}
```

### `Brainrot`

```luau
{
    Id: string,                  -- GUID per instance
    Name: string,                -- canonical brainrot name
    Source: "Hatched" | "Trade" | "Drop" | "Reward" | ...,
    EggType: string?,
    EggRarity: string?,
    MutationTier: number,        -- 1..11
    BaseCPS: number,
    IsMutating: boolean,
    CPS: number,
    IsStealable: boolean,
    Traits: { [string]: any },
    -- ... + a number of mutation/visual fields
}
```

### `Egg`

```luau
{
    Id: string,
    ObtainedFrom: "Roll" | "Reward" | "Trade" | ...,
    IsHatching: boolean,
    HatchTimeLeft: number,
    EventName: string?,
}
```

### `Backpack`

```luau
{
    Eggs: { Egg },
    Brainrots: { Brainrot },
}
```

### `Index`

```luau
{ [tier: number]: { [brainrotName: string]: true } }
```

### `Settings`

The shape comes from `Shared.Info.Settings`:

```luau
{ Music = {Enabled=true, Volume=1}, SFX = {…}, GFX = {…}, Trading = true, Vibration = false }
```

### `WeatherData`

```luau
{
    Name: string,
    Frequency: number,
    Duration: number,
    Rarity: number,
    OnActivation: ((Weather) -> ())?,
    OnDeactivation: ((Weather) -> ())?,
}
```

## When to extend

* New nested profile keys → add or extend a type here so DataComponents,
  PurchaseHandlers and UI all read from the same schema.
* Tools that go into `Backpack` are typed as `Egg` or `Brainrot`. Don't add a
  third sibling — extend `Brainrot` with optional fields if needed.
