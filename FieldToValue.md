> [!WARNING]
> 
> This node is deprecated and is no longer updated. Use it at your own risk.<br/>
> Deprecation reason: "You can just pass `IField` to a regular cast, you don't need anything special." ~ paradox19 (citation needed)

`FieldToValue<T>` is a node provided for convenience, it converts an IField into type `T` or returns null if invalid. It is no different from a regular cast.

# Inputs
## `field` (IField)
The field to be cast to the target type

# Outputs
## `*` (T)
The value of the field.