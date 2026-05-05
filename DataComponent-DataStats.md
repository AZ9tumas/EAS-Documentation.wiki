# DataComponent — DataStats

**File:** [`src/ServerStorage/DataComponents/DataStats.luau`](../src/ServerStorage/DataComponents/DataStats.luau)

Tracks raw session/play-time stats. Has no client-facing API — purely a
listener.

## Lifecycle

| Hook | Action |
| --- | --- |
| `playerAdded` | Sets `profileData.JoinedSessionAt = getUTCtime()`. Sets `FirstTimePlayed` if it was 0 (i.e. the player has never played before). Spawns a `task.spawn` loop that increments `profileData.Playtime` by 1 every second while the player has a Character. |
| `characterAdded` | Resumes the playtime loop after death. |
| `playerRemoving` | Sets `profileData.LeftSessionAt`, pushes the final `Playtime` to the atom. |

## Side effects

* Pushes `clientData.Playtime` and `clientData.FirstTimePlayed` after each tick.
* No remote events.

## Common pitfalls

* `Playtime` is integer seconds, server-time. Don't reset it for tutorial
  resets — it's a lifetime counter.
* The playtime loop only runs while a Character exists. Players standing in
  the lobby with no spawn won't accrue time.
