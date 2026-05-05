# Feature — Conveyors

**File:** [`src/ServerScriptService/General/Conveyors/init.server.luau`](../src/ServerScriptService/General/Conveyors/init.server.luau)

Per-character `LinearVelocity`-driven conveyors. Reads conveyor template
models from `workspace.Conveyors`.

## Workspace shape

```
workspace.Conveyors/
└── <Conveyor1>/
    ├── Start (BasePart)
    ├── End   (BasePart)
    └── ConveyorUnder (BasePart) -- collision part the player walks on
```

The `Start`/`End` parts encode direction; `ConveyorUnder` is the actual walk
surface.

## How it works

* On each `CharacterAdded`, every conveyor in `workspace.Conveyors` clones a
  template `Attachment + LinearVelocity` onto the character's HumanoidRootPart.
* While the character is standing on `ConveyorUnder`, the velocity is
  enabled and oriented along `(End - Start)`.
* Default values: `MaxForce = 200000`, `Speed = 35`.

## Common pitfalls

* The `MaxForce` is intentionally large — lowering it makes the conveyor
  visibly "soft" against player movement.
* Players in tools that override movement (like a Tool with custom CFrame
  manipulation) can break the conveyor's effect.
