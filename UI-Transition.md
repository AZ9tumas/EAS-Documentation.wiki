# UI Overlay — Transition

**File:** [`src/ReplicatedStorage/Client/Interface/UI/Overlays/Transition.luau`](../src/ReplicatedStorage/Client/Interface/UI/Overlays/Transition.luau)

Black-fade screen transition used when teleporting between plot / seller /
shop views.

## Public API

| Function | Purpose |
| --- | --- |
| `Transition.fadeOut(duration?)` | Fade screen to opaque black; resolves when complete |
| `Transition.fadeIn(duration?)` | Fade back to transparent |
| `Transition.run(duration, fn)` | `fadeOut → fn() → fadeIn` |

## Common pitfalls

* If two callers run `Transition.run` concurrently, the inner fade-out
  short-circuits. Wrap UI sequences in a single call.
