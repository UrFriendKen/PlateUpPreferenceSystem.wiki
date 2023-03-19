# Accessing Preference Values

To read and write preference values use:
```cs
public T Get<T>(string key);
public void Set<T>(string key, T value);
```
Currently supported preference types are:
* bool
* int
* float
* string

For example,
```cs
PrefManager.Get<bool>("boolPreference");
```