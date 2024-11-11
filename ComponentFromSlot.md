`ComponentFromSlot<T>` is a simple node, it returns a component of the same target type from the target slot. If there is more than one instance of the target type component on the slot, you can access them using the `componentIndex`.

> [!CAUTION]
> 
> Components are internally stored as unordered structures, meaning the order of components is not consistent across item spawns/worlds. Therefore, you should apply extra caution when accessing components from slots with identical types.

# Inputs
## `slot` (Slot)
The slot to search for the component on

## `componentIndex` (int)
_(optional)_

The index of the component on the slot, returns `NULL` if no component is found at that index.

# Output
## `*` (T)
The found component on the slot, or `NULL` if no component was found (or attempting to access an invalid index)