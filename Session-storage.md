The `LaraUI.Page.Session` context variable stores a dictionary of keys and values. This class exposes the following methods:

- `void SaveValue(string key, string value)` stores a value under a given key.
- `void RemoveValue(string key)` removes a key and its associated value.
- `bool TryGetValue(string key, out string value)` gets the value associated with the specified key.

On Web Services, the `LaraUI.Service.TryGetSession` method retrieves the session whenever the web service is called from a Lara page.