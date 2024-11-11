The `ForeachChildSlot` node is a for loop that iterates over the children of the specified slot and returns them.

# Inputs
## `slot` (Slot)
The slot whose children will be iterated over

## `reverse` (bool)
If the iteration should happen backwards.

# Outputs
## `loopStart` (Call)
Called before the iteration begins

## `loopIteration` (Call)
Called for each iteration

## `loopEnd` (Continuation)
Called once the node has finished executing

## `childSlot` (Slot)
The slot at the current `loopIteration` index.