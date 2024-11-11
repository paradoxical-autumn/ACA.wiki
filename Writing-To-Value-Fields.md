You can write to value fields using the following steps.

1. Extract the field using `FieldFromComponent`
2. Connect it into a `FieldAsVariable<T>` where `T` is your target value type, **the game will say this is an explicit cast** as it returns an invalid variable if `T` is the incorrect type.

# Direct or indirect writes?
- You can connect `FieldAsVariable<T>` directly into the variable of a `ValueWrite` node and it will work properly
- You can also connect `FieldAsVariable<T>` into an indirect write, and it will work properly.

Attached below is an example set up for writing to values.
![2024-11-11 19 05 30](https://github.com/user-attachments/assets/4f00d183-d9ae-4df1-aafe-d420601b34be)
