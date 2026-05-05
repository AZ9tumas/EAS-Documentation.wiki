# Service — AnalyticsService

**File:** [`src/ServerScriptService/Service/AnalyticsService.luau`](../src/ServerScriptService/Service/AnalyticsService.luau)

Lives outside `Server/Services/` so it isn't auto-loaded by the Runtime.
Required directly by anything that wants to log a step.

## Public API

| Function | Purpose |
| --- | --- |
| `AnalyticsService.LogFunnelStep(funnelName, stepNumber, stepName, player)` | Wraps `AnalyticsService:LogFunnelStepEvent` with the shared `funnelSessionId` GUID |

## Funnel session

A single GUID is generated at module load and reused for every funnel step
event for the whole server session. This makes funnel completion-rate analysis
straightforward in the AnalyticsService dashboard.

## Compared with [Module-Analytics](Module-Analytics)

| | `Module-Analytics` | `Service-AnalyticsService` |
| --- | --- | --- |
| Scope | Two specific funnels (Kicked, DataCorruptionFix) | Generic funnel-step logger |
| Use | Called by DataHandler-internal flows | Called by gameplay code |
