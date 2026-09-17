[English](Core-API) | 日本語

中核のプラグイン `DragNWash.ModFramework.dll`、名前空間 `DragNWash.ModFramework` です。

```csharp
[BepInDependency(ModFramework.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## ModFramework

| メンバー | 内容 |
|---|---|
| `const string Guid` | 依存関係に使う `"com.tomxv.dragnwash.modframework"` |
| `const string Version` | フレームワークのバージョン |
| `bool IsReady` | フレームワークの起動が終わると true |
| `event Action Ready` | 起動が終わったときに 1 回だけ呼ばれる。その後に追加したハンドラーはすぐ呼ばれる |
| `void Register(ModInfo info)` | Mods 画面に Mod の情報を伝える。同じ GUID でもう一度登録すると置き換わる |
| `void AddModsPage(ModsScreenPage page)` | Mod の詳細に、ボタンで開く独自のページを足す |

### ModInfo

| プロパティ | 意味 |
|---|---|
| `Guid` | Mod の BepInEx の GUID。必須 |
| `DisplayName` | プレイヤー向けの名前。空白や記号も使える。省略すると BepInEx の名前 |
| `Description` | 1〜2 文の説明 |
| `Authors` | `string[]` |
| `Website` | プロジェクトやダウンロードのページ |
| `UpdateRepository` | GitHub リポジトリを `"owner/name"` で（中核 1.1.0 以降）。中核が 1 日 1 回最新リリースを読み、入っているバージョンより新しければ Mods 画面で **Update** の印と、リリースページを開くボタンを出す。リリースのタグはプラグインのバージョン（`v1.2.0` や `1.2.0`）にすること。ドラフトとプレリリースは知らせない。プレイヤーは確認を止められる |
| `IsLibrary` | ほかの Mod が土台にする前提 Mod なら true。Mods 画面で **Library** の印が付き、必要としている Mod が一覧され、オフにする前に確認が出る |
| `Icon` | `Texture2D`。正方形が理想。`Awake` で作ること（[Assets](Assets-ja) 参照）。`IconPath` より優先 |
| `IconPath` | 登録時に読み込む PNG か JPG のファイル。`Awake` で登録すること |
| `Network` | `NetworkUse[]`。Mod が接続するホストをすべて並べる（中核 1.2.0、実験的）。[外と通信する Mod](Going-online-ja) を参照 |

### ModsScreenPage

BepInEx の設定項目では表せない設定のためのページです。

```csharp
ModFramework.AddModsPage(new ModsScreenPage
{
    Guid = MyMod.Guid,
    Title = "Statistics",
    Build = panel =>
    {
        // panel は RectTransform で、呼ばれるたびに中身が消される。
        // UnityEngine.UI と TextMeshPro の部品で組み立てる。
    },
});
```

## GameOptions

ゲームの Options 画面への行の追加です。ゲームの流れに従います：行を変えるとプレビューされてゲームの **Save** ボタンが出て、**Save** で確定、保存せずに **Back** で保存済みの値に戻り、**Set Default** では指定した既定値になります。ラベルと選択肢は英語で書きます。翻訳 Mod がほかの UI テキストと同じように翻訳します。

```csharp
GameOptions.AddChoice(new OptionsChoice
{
    Id = "com.example.mymod.difficulty",   // 一意。同じ id をもう一度追加しても無視される
    Label = "Difficulty",
    Choices = new[] { "Relaxed", "Normal", "Messy" },
    Section = OptionsSection.Gameplay,       // Gameplay（既定）、Audio、Graphics
    DefaultIndex = 1,                        // -1 なら Set Default で変えない
    GetSaved = () => _difficulty.Value,
    Save = index => _difficulty.Value = index,
    Preview = index => ApplyDifficulty(index), // 任意。表示が変わるたびに呼ばれる
});

GameOptions.AddToggle("com.example.mymod.fastmode", "Fast Mode",
    getSaved: () => _fastMode.Value,
    save: value => _fastMode.Value = value,
    preview: null, section: OptionsSection.Gameplay, defaultValue: false);

// ほかの場所（独自のメニュー、設定ファイルの編集）で値を変えたあと：
GameOptions.Refresh("com.example.mymod.fastmode");
```

`AddChoice` はいつ呼んでもかまいません。ゲームの設定ができた時点で行が出ます。`Id`、`Label`、2 つ以上の `Choices`、`GetSaved`、`Save` のどれかが欠けると `ArgumentException` になります。

## Services

ライブラリが、内部に触らせずにほかの Mod へ API を提供するしくみです。

```csharp
// ライブラリ側（IScoreService はライブラリの DLL で公開する）：
Services.Register<IScoreService>(new ScoreService(), new Version(1, 2), MyLibrary.Guid);

// ライブラリに BepInDependency を持つ Mod の Awake から：
var scores = Services.Get<IScoreService>();

// 強い依存関係がない、または最低バージョンが必要な Mod：
if (Services.TryGet<IScoreService>(out var s, new Version(1, 1))) { /* s を使う */ }
Services.WhenAvailable<IScoreService>(s => { /* 今すぐ、または登録された時点で呼ばれる */ });
```

| メンバー | 内容 |
|---|---|
| `bool Register<T>(T implementation, Version version = null, string ownerGuid = null)` | `T` の提供元を登録する。同じ `T` に 2 つ目の提供元は登録されず、ログに出る |
| `T Get<T>()` | 提供元。なければ null |
| `bool TryGet<T>(out T service, Version minimumVersion = null)` | 指定バージョン以上の提供元があれば取得 |
| `Version GetVersion<T>()` | 提供元が登録したバージョン。なければ null |
| `void WhenAvailable<T>(Action<T> callback)` | 今すぐ、または `T` が登録された時点でコールバックを呼ぶ |

## GameHooks

パッチを当てるゲームのコードが、動いているビルドにまだあるかを確かめます。ゲームのアップデートでゲームが落ちるのではなく、1 つの機能が止まるだけで済むようにするためです。確認に失敗するとログに出て、Mods 画面に **Unavailable on this game build**（このゲームのビルドでは使えない）と表示されます。

```csharp
// "ScrubController" は、パッチを当てるゲームの型の例です。
if (GameHooks.Require(MyMod.Guid, "Faster scrubbing", "ScrubController", "Update"))
{
    harmony.PatchAll(typeof(ScrubPatches));
}

// 自分で確認した結果を記録する：
var method = AccessTools.Method("ScrubController:Update");
GameHooks.Require(MyMod.Guid, "Faster scrubbing", method != null, "ScrubController.Update");
```

| メンバー | 内容 |
|---|---|
| `bool Require(string ownerGuid, string feature, string typeName, string methodName = null)` | 型（とメソッド）があれば true。`typeName` には Harmony と同じ `"Type:Method"` の 1 つの文字列も渡せる。[Inspector](Inspector-ja) の Code 表示がコピーする形そのもの（中核 1.2.0） |
| `bool Require(string ownerGuid, string feature, bool passed, string detail)` | 自分で行った確認を記録し、`passed` を返す |
| `void Unavailable(string ownerGuid, string feature, string reason)` | ゲームのメンバーの有無以外の理由（クラッシュ後に停止、このレンダラーでは不可）で機能を使えない印にする。確認の失敗と同じ表示（中核 1.2.0） |
| `IReadOnlyList<string> UnavailableFeatures(string ownerGuid)` | 確認に失敗した、その Mod の機能 |

## DeveloperTools（実験的、中核 1.2.0）

Mod を作る人や翻訳者のための機能をまとめて切り替える 1 つのスイッチで、**既定はオフ**です。Options → Mods → Drag'n Wash ModFramework → Developer tools。オフの間は [Tool window](Tool-window-ja) は開かず、テクスチャのリロードも断られます。自分の Mod の書き出し、ホットリロード、デバッグ用のキーや窓も、この内側に置いてください（[GUIDE のルール 8](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.ja.md)）。

```csharp
if (DeveloperTools.Enabled) ExportWorkingCopy();
DeveloperTools.WhenEnabled(StartWatchingFiles);   // 今すぐと、その後オンになるたびに
DeveloperTools.Changed += () => { if (!DeveloperTools.Enabled) StopWatchingFiles(); };
```

| メンバー | 内容 |
|---|---|
| `bool Enabled` | 開発者ツールがオンの間 true |
| `event Action Changed` | Mods 画面か設定ファイルでスイッチが変わったとき |
| `void WhenEnabled(Action onEnabled)` | オンなら今すぐ実行し、その後オンになるたびにもう一度実行する |

## GameEvents と SettingMeta（実験的、中核 1.2.0）

- [GameEvents](Game-events-ja)：`GameEvents.OnSceneLoaded`、`OnSceneUnloaded`、`OnGameStarted`、`OnQuitting`。自分の GUID で登録し、Mod ごとに切り離して実行されます。
- [SettingMeta](Settings-meta-ja)：`ConfigDescription` のタグに入れる `SettingMeta` と `SectionMeta` で、設定ページの並び順、上級者向けの項目、再起動が必要な印を決めます。文字列とキー割り当てもページで編集できます。

## GameInfo

| メンバー | 意味 |
|---|---|
| `string UnityVersion` | 例：`6000.3.14f1` |
| `GraphicsDeviceType GraphicsApi` | 使っているグラフィックス API |
| `bool IsDirect3D12` | Direct3D 12 なら true。テクスチャやフォントを起動時に読み込む必要がある（[Assets](Assets-ja) 参照） |
| `OperatingSystemFamily OperatingSystem` | Windows、Linux（Steam Deck）、MacOSX |

## 中核にあるそのほかの機能

- Mods 画面の **オン・オフ** は、プラグインの読み込み前に `BepInEx/patchers/DragNWash.ModFramework.Preloader.dll` が反映します
- **競合の検出：** 起動後、複数の Mod がパッチを当てているゲームのメソッドをログに書き出し、Mods 画面でその Mod に印を付けます。[ほかの Mod と一緒に動かす](Playing-well-with-others-ja) 参照
- **タイトル画面：** ビルド番号の上に、バージョンと読み込んだ BepInEx プラグインの数を表示します
