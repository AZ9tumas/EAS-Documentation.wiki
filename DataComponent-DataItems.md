# DataComponent — DataItems

**File:** [`src/ServerStorage/DataComponents/DataItems.luau`](../src/ServerStorage/DataComponents/DataItems.luau)

Tiny helper for handing the player a Tool from `ServerStorage.Tools`. Used
by tutorials, codes, and the StarterPack handler.

## Public API

| Function | Purpose |
| --- | --- |
| `DataItems.giveItem(player, toolName)` | Clones the matching Tool and parents it to the player's `Backpack` |

## Common pitfalls

* If the player has no Backpack (mid-spawn), the tool is dropped on the
  floor next to the character. Call from `characterAdded` if reliability
  matters.
* The Tool name must exactly match a child of `ServerStorage.Tools`.
