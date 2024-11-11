The `AddComponent` ProtoFlux node is responsible for adding the target component type onto a slot. It is split into two versions, `AddComponent` and `AddComponent<T>`, which both do the same thing except that the latter has the component type hard-coded into the node as a generic type parameter.

When this node is called, it will return the new component as `instantiatedComponent` and call `onAdded`, if it fails it will call `onFailed` without returning the new component.

# Inputs
## `slot` (Slot)
The slot to add the component to.

## `componentType` (Type)
_(only on non-generic version of node)_

The component type to add to the slot.

# Outputs
## `onAdded` (Continuation)
Called when the node succeeds in adding the component to the slot

## `onFailed` (Continuation)
Called when the node fails to add the component to the slot.

## `instantiatedComponent` (Component)
_(specialised type on generic version of node)_

The new component added, or null if the node failed.