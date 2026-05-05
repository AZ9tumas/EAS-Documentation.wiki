# Component — LeaderboardPart (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/LeaderboardPart.luau`](../src/ReplicatedStorage/Client/Components/LeaderboardPart.luau)

CollectionService tag handler for in-world leaderboard parts.
Tag = `LeaderboardPart`.

## Behaviour

* `tagAdded(part)` —
  * Reads `part:GetAttribute("StatName")` (`"Cash" | "Playtime" | "Mutations"`).
  * Clones `Assets.Interface.LeaderboardMain` template into the part's
    `SurfaceGui`.
  * Subscribes to `SyncedState.LeaderboardCache.<StatName>` and re-renders
    the rows whenever the cache updates.
  * Subscribes to `SyncedState.LeaderboardNextUpdateTime` to update the
    "Next refresh" countdown.

## See also

* [DataComponent-DataLeaderboards](DataComponent-DataLeaderboards) — the
  data source.
* [Module-SyncedState](Module-SyncedState) — replication.
