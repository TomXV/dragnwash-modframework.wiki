[English](Flags-and-saves) | 日本語

ライブラリ **Flags and saves**、`DragNWash.ModFramework.Saves.dll`、名前空間 `DragNWash.ModFramework.Saves` です。ゲームのセーブスロットを読み、レベルやフラグを変え、各セーブのすべての版を履歴として残すので、どの変更も元に戻せます。

```csharp
[BepInDependency(GameSaves.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## ゲームのセーブのしくみ

ゲームはスロットごとに `<persistentDataPath>/<steamid>_slot<N>/savegame.dgn` に 1 つのセーブを持ち、セーブのたびに上書きします。ライブラリはファイルが変わるたびに `BepInEx/SaveHistory/<スロット>/` にコピーを取り（プレイヤーは設定でオフにできます）、ライブラリを通した編集の前には **必ず** コピーを取ります。

編集はファイルを書き換えるだけです。ゲームはスロットをロードするときにファイルを読むので、編集を反映するには、プレイヤーがタイトル画面に戻ってスロットをロードします。その後ゲーム内でセーブすると、ファイルはまた上書きされます。

## 読む・書き換える

```csharp
foreach (string slot in GameSaves.Slots())            // 最後に書き込まれた順
{
    int level = GameSaves.ReadLevel(slot);            // 読めなければ -1
    List<SaveFlag> flags = GameSaves.ReadFlags(slot); // ファイルの順
    Logger.LogInfo($"{GameSaves.ShortName(slot)}: level {level}, {flags.Count} flags");
}

string message = GameSaves.SetFlag(MyMod.Guid, slot, "level_1_complete", true);
ToolWindow.ShowNotice(message);   // 編集はすべてプレイヤー向けのメッセージを返す
```

| メンバー | 内容 |
|---|---|
| `List<string> Slots()` | セーブが入っているスロットのフォルダ名 |
| `string ShortName(string slot)` | `76561198000000000_slot1` なら `slot 1` |
| `string SavePath(string slot)` | スロットの `savegame.dgn` のフルパス |
| `string SaveFolder` | ゲームがスロットを置いている場所 |
| `int ReadLevel(string slot)` | レベルの番号 |
| `List<SaveFlag> ReadFlags(string slot)` | `SaveFlag` は `Id` と `Value` を持つ |
| `string SetLevel(string owner, string slot, int level)` | レベルを設定する |
| `string SetFlag(string owner, string slot, string id, bool value)` | フラグを 1 つ設定する。ゲームが一度も設定していなければ追加する |
| `string SetFlags(string owner, string slot, IEnumerable<KeyValuePair<string, bool>> values, string description)` | 複数のフラグを 1 回の編集で（コピー 1 回、書き込み 1 回） |
| `event Action<string> SaveWritten` | ゲームがスロットに新しい内容を書き込んだ（メインスレッド） |

## 履歴

```csharp
List<SaveSnapshot> history = GameSaves.Snapshots(slot);   // 新しい順
string message = GameSaves.Restore(slot, history[1]);      // 置き換えられるセーブも先にコピーされる
```

| メンバー | 内容 |
|---|---|
| `string HistoryFolder` | `BepInEx/SaveHistory` |
| `List<SaveSnapshot> Snapshots(string slot)` | `SaveSnapshot` は `Path`、`Taken`、`Level`、`Label` を持つ |
| `bool SnapshotMatchesSave(string slot, SaveSnapshot snapshot)` | コピーが今のセーブと同じなら true |
| `string Restore(string slot, SaveSnapshot snapshot)` | コピーを戻す。戻したこと自体も元に戻せる |
| `int ImportHistory(string folder)` | 以前に Mod が独自に持っていた履歴フォルダを `HistoryFolder` に移す |

## フラグのカタログ

ゲームは一度でも設定されたフラグしか一覧に持たないので、ライブラリは既知のフラグのカタログを持ち、まだ設定されていないフラグも表示できるようにしています。

```csharp
GameFlags.AddCatalog(Path.Combine(dir, "MyFlags.csv"));   // 列：id,group,set_by,description
FlagInfo info = GameFlags.Find("level_1_complete");
```

| メンバー | 内容 |
|---|---|
| `IReadOnlyList<FlagInfo> Catalog` | カタログのすべてのフラグ。`FlagInfo` は `Id`、`Group`、`SetBy`、`Description` を持つ |
| `FlagInfo Find(string id)` | その id の項目。なければ null |
| `void AddCatalog(string csvPath)` | カタログのファイルを足す。同じ id は最初の行が優先 |
| `void Reload()` | カタログのファイルを読み直す |

## やめてほしいこと

- `savegame.dgn` を自分で書き換えること。いつでも戻せるコピーが残るよう、ライブラリを通してください
