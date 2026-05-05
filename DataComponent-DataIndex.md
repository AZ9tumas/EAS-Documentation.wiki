# DataComponent — DataIndex

**File:** [`src/ServerStorage/DataComponents/DataIndex.luau`](../src/ServerStorage/DataComponents/DataIndex.luau)

Owns the `Index` profile key. The "Index" is a per-player pokédex of every
brainrot ever obtained, keyed by mutation tier (so the legendary form of the
same brainrot counts separately from the common one).

## Profile shape

```luau
profileData.Index = {
    [tier: number] = {
        [brainrotName: string] = true,
    },
}
```

## Public API

| Function | Returns | Purpose |
| --- | --- | --- |
| `DataIndex.AddBrainrotToIndex(player, brainrotTemplate)` | `(added: boolean, alreadyHad: boolean)` | Reads `brainrotTemplate.Name` + `brainrotTemplate.MutationTier` and inserts into the appropriate tier table |
| `DataIndex.HasBrainrot(player, name, tier)` | `boolean` | Lookup |

## Side effects

* Writes `profileData.Index` and pushes `clientData.Index(deepCopy(...))`.
* Called by [DataPlots](DataComponent-DataPlots) on every hatch and on every
  mutation success.

## Common pitfalls

* Mutating tiers must be passed exactly — same brainrot at tier 3 and tier 5
  are two distinct index entries.
* The `[tier]` sub-table is created lazily; UI code should treat
  missing tables as empty.
