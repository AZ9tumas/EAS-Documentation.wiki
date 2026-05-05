# DataComponent — DataLeaderboards

**File:** [`src/ServerStorage/DataComponents/DataLeaderboards.luau`](../src/ServerStorage/DataComponents/DataLeaderboards.luau)

Three OrderedDataStores tracked centrally: **Cash**, **Playtime**,
**Mutations**. The result is mirrored to clients via
[SyncedState.LeaderboardCache](Module-SyncedState).

## DataStore keys

* Production: `"Live-1.0/<Stat>"`
* Studio: `"Studio-1.0/<Stat>"` (isolated)

## Refresh loop

Every 60 seconds (or on the first `playerAdded`):

1. For each stat, `OrderedDataStore:GetSortedAsync(false, 100)` is called,
   pulling the top 100.
2. Results (UserId → value) are joined with `Players:GetNameFromUserIdAsync`
   (cached). Cache TTL is 1 hour.
3. The combined map is written to `SyncedState.LeaderboardCache.<Stat>`.
4. `SyncedState.LeaderboardNextUpdateTime = os.time() + 60`.

## Per-player updates

* `playerRemoving` writes the player's final `Cash`, `Playtime`, and
  `Mutations` into the corresponding OrderedDataStore.

## Client consumption

* The [Component-LeaderboardPart](Component-LeaderboardPart) reads
  `SyncedState.LeaderboardCache` to populate the in-world leaderboards.

## Common pitfalls

* OrderedDataStores have a 1-minute granularity. Don't expect updates to
  show up on the leaderboard until the next refresh.
* `GetSortedAsync` is rate-limited per server. If a server makes too many
  requests, results may be stale.
* Studio prefix means leaderboards in Studio are sandboxed — don't worry
  about polluting prod from Studio testing.
