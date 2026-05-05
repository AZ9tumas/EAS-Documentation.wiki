# Component — MutatingModel (client tag)

**File:** [`src/ReplicatedStorage/Client/Components/MutatingModel.luau`](../src/ReplicatedStorage/Client/Components/MutatingModel.luau)

CollectionService tag handler for brainrots that are mid-mutation. Tag =
`MutatingModel`. Drives the highlight pulse during the mutation animation.

## Behaviour

* `tagAdded(model)` — wraps the model in a `Highlight` whose alpha pulses on
  a `2.5 Hz` cosine — `0.4 + 0.4 * cos(t * 2π * 2.5)`.
* `tagRemoved(model)` — destroys the highlight and disposes the loop.

## Usage

The server adds the tag for the duration of the mutation cycle and removes it
on success/failure.
