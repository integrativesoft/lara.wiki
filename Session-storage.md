The `context` variable passed on page loads and events contains a `Session` property that stores a dictionary of keys and values. This class exposes the following methods:

- `void SaveValue(string key, string value)` stores a value under a given key.
- `void RemoveValue(string key)` removes a key and its associated value.
- `bool TryGetValue(string key, out string value)` gets the value associated with the specified key.

Both Web Services and Pages published through Lara expose the `Session` class over their corresponding `context` parameters. This means that a web service can check for a current session and its data, and thus know whether the request comes from a specific browser session.
