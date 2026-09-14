English | [日本語](Flags-and-saves-ja)

The **Flags and saves** library, `DragNWash.ModFramework.Saves.dll`, namespace `DragNWash.ModFramework.Saves`. Reads the game's save slots, changes their level and flags, and keeps a history of every version of each save so any change can be undone.

```csharp
[BepInDependency(GameSaves.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## How the game saves

The game keeps one save per slot at `<persistentDataPath>/<steamid>_slot<N>/savegame.dgn` and overwrites it on every save. The library copies the file into `BepInEx/SaveHistory/<slot>/` whenever it changes (players can turn that off in its settings) and **always** before an edit made through the library.

Edits only rewrite the file. The game reads it when a slot is loaded, so for an edit to take effect the player returns to the title screen and loads the slot. Saving in game afterwards overwrites the file again.

## Reading and editing

```csharp
foreach (string slot in GameSaves.Slots())            // most recently written first
{
    int level = GameSaves.ReadLevel(slot);            // -1 when unreadable
    List<SaveFlag> flags = GameSaves.ReadFlags(slot); // in file order
    Logger.LogInfo($"{GameSaves.ShortName(slot)}: level {level}, {flags.Count} flags");
}

string message = GameSaves.SetFlag(MyMod.Guid, slot, "level_1_complete", true);
ToolWindow.ShowNotice(message);   // every edit returns a message for the player
```

| Member | What it does |
|---|---|
| `List<string> Slots()` | Slot folder names that hold a save |
| `string ShortName(string slot)` | `slot 1` for `76561198000000000_slot1` |
| `string SavePath(string slot)` | Full path of the slot's `savegame.dgn` |
| `string SaveFolder` | Where the game keeps its slots |
| `int ReadLevel(string slot)` | The level index |
| `List<SaveFlag> ReadFlags(string slot)` | `SaveFlag` has `Id` and `Value` |
| `string SetLevel(string owner, string slot, int level)` | Sets the level |
| `string SetFlag(string owner, string slot, string id, bool value)` | Sets one flag, adding it if the game never set it |
| `string SetFlags(string owner, string slot, IEnumerable<KeyValuePair<string, bool>> values, string description)` | Several flags in one edit (one snapshot, one write) |
| `event Action<string> SaveWritten` | The game wrote a slot with new content (main thread) |

## History

```csharp
List<SaveSnapshot> history = GameSaves.Snapshots(slot);   // newest first
string message = GameSaves.Restore(slot, history[1]);      // the replaced save is snapshotted first
```

| Member | What it does |
|---|---|
| `string HistoryFolder` | `BepInEx/SaveHistory` |
| `List<SaveSnapshot> Snapshots(string slot)` | `SaveSnapshot` has `Path`, `Taken`, `Level` and `Label` |
| `bool SnapshotMatchesSave(string slot, SaveSnapshot snapshot)` | True when the snapshot equals the current save |
| `string Restore(string slot, SaveSnapshot snapshot)` | Puts a snapshot back; can itself be undone |
| `int ImportHistory(string folder)` | Moves an older history folder of your own into `HistoryFolder` |

## The flag catalog

The game only lists flags that were set at least once, so the library keeps a catalog of known flags to show unset ones too.

```csharp
GameFlags.AddCatalog(Path.Combine(dir, "MyFlags.csv"));   // columns: id,group,set_by,description
FlagInfo info = GameFlags.Find("level_1_complete");
```

| Member | What it does |
|---|---|
| `IReadOnlyList<FlagInfo> Catalog` | Every catalogued flag. `FlagInfo` has `Id`, `Group`, `SetBy`, `Description` |
| `FlagInfo Find(string id)` | The entry, or null |
| `void AddCatalog(string csvPath)` | Adds a catalog file; the first row for an id wins |
| `void Reload()` | Reads the catalog files again |

## Do not

- Write `savegame.dgn` yourself. Go through the library so there is always a copy to go back to.
