`FieldFromComponent` is a node that returns the target `IField` of a component, based off of name.

# Inputs
## `component` (Component)
The component to search.

## `fieldName` (string)
The field to search for.

# Outputs
## `*` (IField)
The target field, this can be converted into any type as needed. Casting to an incorrect type will result in a `NULL` being passed instead. Please see [[Ref Fields]] for more information.