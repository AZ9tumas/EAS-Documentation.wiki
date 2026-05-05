# UI Overlay — Notification

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Overlays/Notification.luau`](../src/ReplicatedStorage/Client/Interface/UI/Overlays/Notification.luau)

Renders the slide-in notification toasts (top-of-screen).

## Behaviour

* Listens to `Network.Notifications.Success`, `Warning`, `Info`, `Error`.
* For each event, clones `Assets.Interface.NotificationText` template,
  parents to `playerGui.HUD.Notifications`, fades in, holds for ~4 s, fades
  out.
* Automatically stacks vertically using a `UIListLayout`.

## See also

* `Network.Notifications.*` — see [Module-Network](Module-Network).
