# DataComponent — DataCharacters

**File:** [`src/ServerStorage/DataComponents/DataCharacters.luau`](../src/ServerStorage/DataComponents/DataCharacters.luau)

Tiny lifecycle hook that re-parents every player Character into
`workspace.Characters` so other systems (Conveyors, Stealing, Weather VFX,
proximity prompts) can iterate `workspace.Characters` instead of
`workspace:GetChildren()`.

## Lifecycle

| Hook | Action |
| --- | --- |
| `characterAdded(player, character)` | `character.Parent = workspace.Characters` |

If `workspace.Characters` doesn't exist, it is created lazily.

## Common pitfalls

* This is a deliberate departure from the default `workspace` parenting.
  Other code (e.g. ragdoll plugins) that hard-codes `workspace[name]` will
  not find characters.
