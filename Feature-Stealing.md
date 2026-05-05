# Feature — Stealing

Stealing is the PvP layer — one player can take a **brainrot from another
player's plot** if the target hasn't shielded it.

## Server flow

`Network.Plots.StealBrainrot:FireServer(targetPlayer, brainrotId)` →
`DataPlots.HandleStealing(stealer, targetPlayer, brainrotId)` performs:

1. Confirm `targetPlayer` is online and has a plot.
2. Confirm the brainrot exists on a slot (not in backpack).
3. Confirm `brainrot.IsStealable == true`.
4. Confirm the target does **not** have `Magic Shield` active:
   * `PlayerAttributes.MagicShieldPerm` (from `Magic Shield (Perm)` gamepass), or
   * `PlayerAttributes.MagicShieldUntil > getUTCtime()` (from product).
5. Confirm proximity — stealer's character within range of target's plot.
6. Apply the matching steal cooldown via `PlayerCooldowns`.
7. If the brainrot is **high-tier** (mutation tier > `GlobalSettings.HighTierMutationsAreOver`),
   require the high-tier steal product — the corresponding handler in
   `ProductPurchaseHandlers` calls a "set high-tier steal allowed" flag for
   the next steal attempt.
8. Move the brainrot from target slot → stealer slot, fire notifications.

## Magic Shield product

The non-permanent shield is granted by a developer product (sets
`PlayerAttributes.MagicShieldUntil`). The permanent gamepass is checked on
every steal attempt.

## Anti-cheat principles

* Server-side range check (no client-asserted distance).
* `IsStealable` is set by `DataPlots` based on rarity/tier — clients can't
  flip it.
* Cooldowns prevent rapid re-attempts.

## Common pitfalls

* Steal targets that change plots between request and resolve are silently
  rejected — the UI must re-fetch.
* Successful steals trigger `EggHatchVFX` on the destination slot for visual feedback.
