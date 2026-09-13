# Advanced Usage

`JsonFile<T>` is intentionally small — one class, a handful of members (see [API Overview](API-Overview)). What follows are the behaviors worth knowing once you're past a basic save/load.

## Works with any `new()`-able type, not just POJOs

`T` only needs a public parameterless constructor — collections work fine:

```csharp
using MarcusMedina.IO.JsonFile;

var log = new JsonFile<List<string>>("app-log");
log.Data ??= [];
log.Data.Add("Started");
log.Save();
```

## Failures are swallowed, not thrown

`Load()` and `Save()` catch `IOException`/`JsonException` internally and only report through `Debug.WriteLine` — they never throw. A missing or corrupt file quietly becomes `new T()` on load; a serialization failure during `Save()` quietly writes nothing (or stale `json = ""`) rather than raising an error. If your app needs to know a save/load actually succeeded, check the file on disk yourself rather than relying on an exception.

## Backups are single-level and happen on every `Save()`

Before writing, `Save()` deletes any existing `{Filename}.{Suffix}.bak`, then renames the current `{Filename}.{Suffix}` to `.bak`. That means:

- You only ever get **one** backup generation — saving twice in a row loses the state from two saves ago.
- The very first `Save()` (no prior file) produces no `.bak` yet.

```csharp
var settings = new JsonFile<AppSettings>("settings");
settings.Save(); // settings.json written, no .bak yet
settings.Data.Volume = 50;
settings.Save(); // settings.json -> settings.json.bak, new settings.json written
```

## Customizing serialization

`Format` is a plain `System.Text.Json.JsonSerializerOptions` set in the constructor (indented, nulls omitted on write, reference cycles ignored) — replace it wholesale if you need different behavior, e.g. camelCase property names or compact output:

```csharp
using System.Text.Json;

var data = new JsonFile<AppSettings>("settings")
{
    Format = new JsonSerializerOptions
    {
        WriteIndented = false,
        PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    },
};
data.Save();
```

## `Dispose()` clears `Data` after saving

`Dispose()` calls `Save()` and then sets `Data` back to `default` (`null` for reference types). Don't keep using the `JsonFile<T>` instance — or its `Data` — after a `using` block ends; grab what you need before it goes out of scope.
