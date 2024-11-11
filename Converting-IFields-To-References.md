When working with [[FieldFromComponent]], you will be returned an `IField` but you may have noticed that when that field points to a reference, it returns the `RefID` of the target? This is intended behaviour by FrooxEngine and is easily overcome.

1. Spawn out a `ReferenceTarget<T>` node from the base game node browser (`References/ReferenceTarget<T>`)
2. Set `T` to the type you are expecting, if this is incorrect it will return null.
3. Connect the output from [[FieldFromComponent]] into the reference target, **the game will warn you about an explicit cast.** This happens as the cast will return null if the incorrect type is used.

Provided below is an example item, demonstrating this behaviour:<br>
[RefTarget Example.zip](https://github.com/user-attachments/files/17707262/RefTarget.Example.zip)