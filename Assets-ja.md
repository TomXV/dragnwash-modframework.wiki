[English](Assets) | 日本語

ライブラリ **Assets**、`DragNWash.ModFramework.Assets.dll`、名前空間 `DragNWash.ModFramework.Assets` です。ゲームのフォントでは出せない文字のためのフォントと、テクスチャやアセットバンドルの読み込みを、Direct3D 12 でゲームを落とさずに行います。

```csharp
[BepInDependency(GameFonts.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## タイミングが重要な理由

Drag'n Wash は Unity 6000.3 で動いていて、**Direct3D 12**（Windows の既定）では、テクスチャやフォントアトラスを作ったりアップロードしたりするタイミングが悪いと、`D3D12ScratchAllocator` でゲームが落ちることがあります（Unity の不具合 UUM-140564）。そのため：

- **テクスチャ、バンドル、フォントはプラグインの `Awake` で読み込み**、返ってきたオブジェクトを持ち続けてください
- それより後に何かするときは、`GameInfo.IsDirect3D12` か `GameFonts.RuntimeUploadsAreSafe` を先に確かめてください。Vulkan（Steam Deck）と Direct3D 11 では、実行中のアップロードも問題ありません
- それでも落ちるプレイヤーには、Steam の起動オプションの `-force-d3d11` が回避策です

## テクスチャとアセットバンドル

```csharp
private Texture2D _sign;
private AssetBundle _bundle;

private void Awake()
{
    string dir = Path.GetDirectoryName(Info.Location);
    _sign = GameAssets.LoadTexture(Path.Combine(dir, "sign.png"));
    _bundle = GameAssets.LoadBundle(Path.Combine(dir, "mymod.bundle"));
}
```

| メンバー | 内容 |
|---|---|
| `Texture2D LoadTexture(string path)` | PNG か JPG を読み込む。同じファイルから読み込み済みならそれを返す。ファイルがない、画像でない場合は null |
| `AssetBundle LoadBundle(string path)` | バンドルを開く。同じファイルから開き済みならそれを返すので、同じバンドルを同梱した 2 つの Mod でも失敗しない。ファイルがなければ null |

どちらも、危険なグラフィックス API で遅いタイミングに呼ばれると、ログに警告を出します。

## どの言語でも出せるフォント

ゲームのフォントはラテン文字向けです。日本語、中国語、韓国語、ヘブライ語などは、ライブラリがシステムのフォントを読み込み、TextMeshPro の代替フォントに加えます。

```csharp
private void Awake()
{
    // その言語で表示しうるテキストを、起動時にすべて準備する
    GameFonts.Prepare("ja", myJapaneseTexts);
    GameFonts.Prepare("zh-Hans", myChineseTexts);

    // 今表示する言語に合わせて、代替フォントの順番を並べる
    GameFonts.SetLanguage("ja");
}
```

| メンバー | 内容 |
|---|---|
| `void Prepare(string language, IEnumerable<string> texts)` | テキストが必要とする文字体系ごとにフォントを読み込み、文字を今ラスタライズする。`Awake` か `Update` から呼ぶ。準備済みの文字は負担にならない |
| `void SetLanguage(string language)` | その言語のフォントを先頭にする（中国語のテキストが日本語のフォントではなく中国語のフォントで出るように）。ほかが追加した代替フォントはその後ろに残る |
| `string Language` | 最後に設定した言語 |
| `event Action CharactersPrepared` | 新しい文字やフォントを準備したあとに呼ばれる |
| `string PreparedCharacters` | これまでに準備したすべての文字。同じテキストを別のフォント（IMGUI）で描くとき用（[[Tool window|Tool-window-ja]] 参照） |
| `int CountUnprepared(IEnumerable<string> texts)` | 準備していない、ASCII 以外の文字の種類の数 |
| `void AddFontFolder(string folder)` | システムのフォントより先に探す、`.ttf`・`.otf`・`.ttc` のフォルダ。ライブラリ自身の `fonts` フォルダはいつも探す |
| `bool RuntimeUploadsAreSafe` | Direct3D 12 では false |

言語は `ja`、`zh-Hans`、`zh-Hant`、`ko`、`he` のようなロケールコードで指定します。

ライブラリの設定 **AtlasPointSize**（Mods 画面）で、代替フォントの文字の鮮明さを変えられます。

## やめてほしいこと

- `TMP_Settings.fallbackFontAssets` に自分で追加すること。この一覧はライブラリが全員のために並べています
- Direct3D 12 で、テクスチャ・フォント・バンドルを「必要になったとき」に読み込むこと
