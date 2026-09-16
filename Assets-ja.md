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

## テクスチャの差し替え（実験的、Assets 1.1.0）

差し替えたいゲームのテクスチャの名前で PNG を同梱すれば、あとはライブラリがやります。

```
BepInEx/plugins/<あなたの Mod>/assets/textures/<テクスチャ名>.png
```

テクスチャの名前は、[Tool window](Tool-window-ja) の **Assets** タブに出るものです。起動時にライブラリがこのファイルを全部読み込み（Direct3D 12 でアップロードが安全なのはこの時点です）、シーンが読み込まれるたびに、元のテクスチャを使っていたマテリアルのプロパティとスプライトすべてに入れます。スプライトは rect、pivot、pixels-per-unit を引き継ぐので、PNG は元と同じサイズにしてください。`AssetReplacements.ApplyNow()` は、その後にゲームが作ったマテリアルやスプライトにも同じことをします。2 つの Mod が同じテクスチャを差し替えたときは、両方の名前が log とタブに出て、フォルダ名の並びで後ろの Mod が勝ちます。黙って上書きすることはありません。

`AssetCatalog.Textures()`、`Materials()`、`Meshes()`、`Shaders()` が、いま読み込まれているものを、名前、サイズ、形式、使っているマテリアルとスプライトの数とともに一覧にします。読み込み済みオブジェクトをすべて走査するので、毎フレームではなく、ボタンを押したときに呼んでください。

Assets タブの **Reload files**（[Console](Console-ja) の `assets reload` でも可）は、変わった PNG をゲームを動かしたまま読み直します。`[Reload] WatchFiles` なら、ファイルが変わってから 0.5 秒後に自動で読み直します（Direct3D 12 では動きません）。どちらも **Developer tools** がオンのときだけです。リロード中のクラッシュは印のファイルで次の起動時に分かり、Mods 画面にそう出て、自分で戻すまでリロードはオフになります。詳しい話と、メッシュや書き出しの予定：[docs/ASSET_TOOL.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/ASSET_TOOL.ja.md)。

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
| `string PreparedCharacters` | これまでに準備したすべての文字。同じテキストを別のフォント（IMGUI）で描くとき用（[Tool window](Tool-window-ja) 参照） |
| `int CountUnprepared(IEnumerable<string> texts)` | 準備していない、ASCII 以外の文字の種類の数 |
| `void AddFontFolder(string folder)` | システムのフォントより先に探す、`.ttf`・`.otf`・`.ttc` のフォルダ。ライブラリ自身の `fonts` フォルダはいつも探す |
| `bool RuntimeUploadsAreSafe` | Direct3D 12 では false |

言語は `ja`、`zh-Hans`、`zh-Hant`、`ko`、`he` のようなロケールコードで指定します。

ライブラリの設定 **Font atlas point size**（Mods 画面の **Show advanced settings** をオンにすると出ます。再起動後に反映）で、代替フォントの文字の鮮明さを変えられます。

## やめてほしいこと

- `TMP_Settings.fallbackFontAssets` に自分で追加すること。この一覧はライブラリが全員のために並べています
- Direct3D 12 で、テクスチャ・フォント・バンドルを「必要になったとき」に読み込むこと
