# DataComponent — DataBackpack

**File:** [`src/ServerStorage/DataComponents/DataBackpack.luau`](../src/ServerStorage/DataComponents/DataBackpack.luau)

Owns the `Backpack` profile key (`{ Eggs = {…}, Brainrots = {…} }`). Used by
`DataPlots` for every operation that adds/removes from the backpack
(rolling, hatching, stealing, trading, selling).

## Profile shape

```luau
profileData.Backpack = {
    Eggs       = { Egg, ... },          -- Types.Egg
    Brainrots  = { Brainrot, ... },     -- Types.Brainrot
}
```

## Public API

| Function | Purpose |
| --- | --- |
| `DataBackpack.addEgg(player, egg)` | Pushes the typed egg if `#Eggs < BackpackEggsLimit` |
| `DataBackpack.removeEgg(player, eggId)` | Pops by GUID |
| `DataBackpack.findEgg(player, eggId)` | Returns `(egg, index)` |
| `DataBackpack.addBrainrot(player, brainrot)` | Same for brainrots / `BackpackHatchablesLimit` |
| `DataBackpack.removeBrainrot(player, brainrotId)` | – |
| `DataBackpack.findBrainrot(player, brainrotId)` | – |
| `DataBackpack.isFull(player, kind)` | `kind` ∈ `{"Eggs","Brainrots"}` |

## Side effects

* Every mutation pushes the **whole** `Backpack` deep-copy to
  `clientData.Backpack` — Charm needs an entirely new table reference to fire.
* Limits come from [`GlobalSettings`](Module-GlobalSettings):
  `BackpackEggsLimit = 15`, `BackpackHatchablesLimit = 15`.

## Common pitfalls

* Always check `isFull` before granting from a code/reward path — failing to
  do so silently drops items.
* GUIDs are stable across sessions; never index by name only.
