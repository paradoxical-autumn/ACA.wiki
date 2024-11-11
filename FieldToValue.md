`FieldToValue<T>` is a node that converts an IField into type `T` or returns null if invalid. It is provided as converting an `IField` to a value is not something that is normally possible in the base game.

# Inputs
## `field` (IField)
The field to be cast to the target type

# Outputs
## `*` (T)
The value of the field.