# Component — GroupChest (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/GroupChest.luau`](../src/ReplicatedStorage/Client/Components/GroupChest.luau)

CollectionService tag handler for the in-world group-reward chest.
Tag = `GroupChest`.

## Behaviour

* `tagAdded(chestModel)` —
  * Adds a continuous bob + slow rotation animation.
  * Connects `Touched` on the Hitbox part: opens the `GroupReward` tab via
    [InterfaceTabUtil](Module-InterfaceTabUtil).
* `tagRemoved(chestModel)` — disposes the trove.

## Server side

The actual claim is server-validated by
[Component-GroupChestPrompt](Component-GroupChestPrompt) /
[DataComponent-DataGroupRewards](DataComponent-DataGroupRewards). The chest
is destroyed (or has its tag removed) once the player has claimed.

## Common pitfalls

* The chest's `Touched` event fires for the player's body parts *and* tools
  — the handler debounces to avoid double-opening.
