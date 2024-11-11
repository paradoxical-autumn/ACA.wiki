You can write references to an `IField` similarly to [[Writing a Value|Writing To Value Fields]] with the following steps.

1. Extract the field using `FieldFromComponent`
2. Connect it to `FieldAsVariable<T>` where `T` is your target value type, **the game will say this is an explicit cast** as it returns an invalid variable if `T` is the incorrect type.

# Direct or indirect writes?
- You can connect `FieldAsVariable<T>` directly into the variable of a `ObjectWrite` node and it will work correctly.
- You can also connect `FieldAsVariable<T>` into an indirect write, and it will work properly.

Attached below is an example set up for writing to reference fields.
![2024-11-11 19 14 21](https://github.com/user-attachments/assets/4b1f70de-184a-4ff7-9838-fd2688f1ae7a)
