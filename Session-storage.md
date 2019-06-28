## Session storage

Session storage functions are available starting from version 0.4.12.

The `context` variable passed on page loads and events contains a `Session` property that stores a dictionary of keys and values. The `Session` class that exposes the following methods:

- `void SaveValue(string key, string value)` stores a value under a given key.
- `void RemoveValue(string key)` removes a key and its associated value.
- `bool TryGetValue(string key, out string value)` gets the value associated with the specified key.

Both webservices and pages published through Lara expose the `Session` class over their corresponding `context` parameters.