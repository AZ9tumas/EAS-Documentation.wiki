# Module — Analytics

**File:** [`src/ServerStorage/Modules/Analytics.luau`](../src/ServerStorage/Modules/Analytics.luau)

Thin wrapper around Roblox's `AnalyticsService` for game-specific funnels.
Currently exposes two helpers — both are server-only.

## Public API

| Function | Purpose |
| --- | --- |
| `Analytics.Kicked(player, reason)` | Logs a "PlayerKicked" funnel step with the reason |
| `Analytics.DataCorruptionFix(player)` | Logs a "DataCorruptionFix" funnel when a profile fails reconciliation and gets reset |

## Funnel session ID

A single GUID is generated at module load and reused for the whole server
session — every funnel-step log uses the same `funnelSessionId`. This lets
the analytics dashboard group events into per-server funnels.

## See also

* [Service-AnalyticsService](Service-AnalyticsService) — the higher-level
  service that wraps generic funnel-step events.
