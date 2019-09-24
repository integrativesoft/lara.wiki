## Storage in context session variable

The `LaraUI.Page.Session` context variable stores a dictionary of keys and values. This class exposes the following methods:

- `void SaveValue(string key, string value)` stores a value under a given key.
- `void RemoveValue(string key)` removes a key and its associated value.
- `bool TryGetValue(string key, out string value)` gets the value associated with the specified key.

On Web Services, the `LaraUI.Service.TryGetSession` method retrieves the session whenever the web service is called from a Lara page.

## Storage using `DocumentLocal<T>` and `SessionLocal<T>`

The class `DocumentLocal<T>` allows to store variables that are scoped to each document.

Similarly, the class `SessionLocal<T>` allows to store variables scoped to each session. A 'session' is the group of all tabs open by the same user on the same browser.

Example:

```csharp
static class MyClass
{
    readonly static DocumentLocal<int> myNumber = new DocumentLocal<int>();
    readonly static SessionLocal<string> myText = new SessionLocal<string>();

    // stores a different int per document
    public static int MyDocumentNumber
    {
        get => myNumber.Value;
        set => myNumber.Value = value;
    }

    // stores a different string per session
    public static string MySessionText
    {
        get => myText.Value;
        set => myText.Value = value;
    }
}
```
