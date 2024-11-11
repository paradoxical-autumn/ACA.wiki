When working with [[FieldFromComponent]], you will be returned an `IField` but you may have noticed that when that field points to a reference, it returns the `RefID` of the target. This is intended behaviour by FrooxEngine and is easily overcome.

1. Spawn out a `ReferenceTarget<T>` node from the base game node browser (`References/ReferenceTarget<T>`)
2. Set `T` to the type you are expecting, if this is incorrect it will return null.
3. Connect the output from [[FieldFromComponent]] into the reference target, **the game will warn you about an explicit cast.** This happens as the cast will return null if the incorrect type is used.

Provided below is an image showing this behaviour
![2024-11-11 19 19 24](https://github.com/user-attachments/assets/d8e9b17e-4451-4e6c-ae63-069f26b2aa84)
