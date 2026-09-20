[English](Assets) | 日本語

ライブラリ **Assets**、`DragNWash.ModFramework.Assets.dll`、名前空間 `DragNWash.ModFramework.Assets` です。ゲームのフォントでは出せない文字のためのフォント、Direct3D 12 でゲームを落とさないテクスチャやアセットバンドルの読み込み、そしてアセットの道具（何が読み込まれているかを見る、ゲームのテクスチャを自分のものに差し替える）を提供します。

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

## アセットの道具

> **実験的な機能です。** Assets ライブラリ 1.1.0（2026-09-17 リリース）から入っています。

フレームワークはゲームのアセットを扱う道具を提供します。それで何を作るかは、REFramework などと同じく、使う人の責任です。ここにあるものは、ゲームのアセットを配布しません。手を加えていないゲームのデータはリポジトリにもリリースにも入れず（フレームワーク自身については CI が確かめます）、手で作ったものや手を加えたものは [コンテンツの方針](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.ja.md) に従います（[ほかの Mod と一緒に動かす](Playing-well-with-others-ja) のルール 7）。

### 覗く

`AssetCatalog.Textures()`、`Materials()`、`Meshes()`、`Shaders()` が、いま読み込まれているものを、名前、サイズ、形式、CPU から読めるか、使っているマテリアルとスプライトの数とともに一覧にします。その種類の読み込み済みオブジェクトをすべて走査するので、毎フレームではなく、ボタンを押したときに呼んでください。

[Tool window](Tool-window-ja) が入っていれば、**Assets** タブ（F1。**Developer tools** がオンのとき）で、テクスチャを絞り込み付きで一覧し、Mod が同梱した差し替えと、2 つの Mod がぶつかった場所を表示し、**Apply replacements** と **Reload files** のボタンが使えます。テクスチャの名前をクリックすると **プレビュー** が出ます。GPU 上のテクスチャをそのまま、市松模様の上に収まる大きさで、サイズ、形式、使っているものとともに表示します。一覧の横か、狭い窓では一覧の上に出ます。

[Console](Console-ja) では：`assets textures [filter]`、`assets replacements`、`assets apply`、`assets reload`。

### 差し替える

差し替えたいゲームのテクスチャの名前で、PNG を Mod のフォルダに置きます。

```
BepInEx/plugins/<あなたの Mod>/assets/textures/<テクスチャ名>.png
```

テクスチャの名前は、Assets タブに出るものです。起動時にライブラリがこのファイルを全部読み込み（Direct3D 12 でテクスチャのアップロードが安全なのはこの時点です）、シーンが読み込まれるたびに、元のテクスチャを使っていたマテリアルのプロパティとスプライトすべてに入れます。スプライトは rect、pivot、pixels-per-unit を引き継ぎます。PNG は元と同じサイズにしてください。違うサイズなら、rect は画像に合わせて拡大縮小されます。`AssetReplacements.ApplyNow()` は、その後にゲームが作ったマテリアルやスプライトにも同じことをします。

2 つの Mod が同じテクスチャを差し替えたときは、フォルダ名の並びで後ろの Mod が勝ち、両方の名前がログと Assets タブに出ます。黙って上書きすることはありません。

まだないもの：メッシュ、シェーダー、名前以外の条件で対象を選ぶこと。ボーン付きのメッシュ（キャラクター）は当面対象外です。

### ゲームを動かしたままの読み直し

Assets タブの **Reload files**（または `assets reload`）は、差し替えの PNG をすべて読み直し、中身が変わったものを入れ替えて当て直します。**Apply replacements** は、すでに読み込んであるテクスチャにマテリアルとスプライトを向け直すだけです。ライブラリの設定で `[Reload] WatchFiles = true` にすると、PNG がディスク上で変わったとき、最後の書き込みから 0.5 秒後に自動で読み直します（Direct3D 12 では動きません）。どちらも **Developer tools** がオンのときだけです。

読み直しはゲームを動かしたままテクスチャをアップロードするので、Direct3D 12 ではゲームが落ちることがあります。ネイティブのクラッシュは捕まえられないため、ライブラリはアップロードの直前に印のファイル（`BepInEx/config/<Assets の GUID>.reload-in-progress`）を書き、終わったら消します。次の起動で印が残っていれば、前回の読み直しでゲームが落ちたということです。ログと Mods 画面にそう出て、`[Reload] AllowReload` は自分で戻すまでオフになり、Direct3D 12 で 2 回続いたらボタンはオフのままになります。起動オプションに `-force-d3d11` を付けて作業すれば、この心配はなくなります。

ライブラリが検知できる失敗は、ファイルごとに扱い、ほかのファイルを止めません。画像でない PNG や、描画ソフトが保存中のファイル（3 回やり直します）は、前のテクスチャのままにして、**Show replacements** に理由つきで並びます。

### 言語ごとの画像

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

Assets 1.2.0 では、日本語に訳した看板のように、1 つの言語のときだけ使う画像を Mod が同梱できます。Drag'n Wash Localization の翻訳した画像はこれを使っています。

```csharp
private void Awake()
{
    GameFonts.SetLanguage("ja");
    string root = Path.Combine(Path.GetDirectoryName(Info.Location), "pictures");
    // pictures/<言語>/textures/<テクスチャ名>.png
    AssetReplacements.AddLanguageFolder(MyMod.Guid, root, "textures");
}
```

- `AssetReplacements.AddLanguageFolder(guid, root, subfolder)` は `<root>/<言語>/<subfolder>/*.png` を読みます。画像は `GameFonts.Language` がその言語のときだけ使われ、同じテクスチャの言語を問わない差し替えより優先されます（両方の名前がログに出ます）。`Awake` から、`GameFonts.SetLanguage` のあとに呼んでください。
- 読み込むのは使っている言語だけです。言語を変えると前の言語の画像を戻し、新しい言語の画像を読み込みます。Direct3D 12 では新しい画像は再起動まで待ち、そのとき使われる言語は `AssetReplacements.PendingLanguage` で分かります。
- その言語に画像がないテクスチャは、その言語の `fallback.txt`（`<root>/<言語>/<subfolder>/` に置き、1 行に 1 言語、順番どおり。`#` から始まる行はコメント）に書いた言語へ、次に言語を問わない差し替えへ、最後にゲーム自身のものへと戻ります。読み込めなかった画像も同じように戻ります。
- `AssetReplacements.SetLanguageFoldersEnabled(guid, on)` で、Mod の画像をオフ・オンにできます。そのあとと、言語を変えたあとに `AssetReplacements.Changed` が呼ばれます。
- `TextureReplacement.Language` は画像がどの言語のものかを表し、Assets タブにも出ます。
- 差し替えは元に戻せます。ライブラリは、マテリアルの各プロパティとスプライトを使う各部品が前に何を持っていたかを覚えています。

同じバージョンで、[操作の登録簿](Operations-ja) に読み取りの操作が加わります：`assets.textures.list`、`assets.materials.list`、`assets.meshes.list`（名前で絞り込み可）、`assets.replacements.list`（どのゲームのテクスチャを、どの Mod が、どの言語で差し替えているか）、`assets.fonts.language`。

### 予定：取り出しと取り込み

まだ作っていません。予定では、平文の形にできる種類はすべてファイルに書き出し、手を加え、Mod から取り込めるようにします。Mod のリリースに何を入れてよいかはコンテンツの方針に従います。手で作ったものか手を加えたものはよく、ゲームのデータそのままは入れません。

| 種類 | 書き出し | 取り込み（Mod が同梱） |
|---|---|---|
| テクスチャ、スプライト | PNG。GPU から読み戻すので、ゲームの圧縮テクスチャでも取れる | PNG。今と同じ（`assets/textures/`） |
| メッシュ（ボーンなし） | OBJ | OBJ。同じ名前のメッシュを差し替える（`assets/meshes/`） |
| マテリアル | JSON。シェーダーのプロパティの値とキーワード | 変える値だけを書いた JSON（`assets/materials/`） |
| シェーダー | JSON。プロパティとキーワード（コンパイル済みのシェーダーは含まない） | なし |
| AudioClip | WAV。サンプルを読めるクリップだけ（ストリーミングのものは不可） | WAV。同じ名前のクリップを差し替える（`assets/audio/`） |
| ScriptableObject などシリアライズできるもの | シリアライズされるフィールドの JSON | 変えるフィールドだけを書いた JSON（`assets/data/`） |
| テキストと会話 | Drag'n Wash Localization の書き出し | その翻訳パック |

書き出しは `BepInEx/exports/<ゲームのビルド>/<種類>/` に `NOTICE.txt` を添えて置く予定で、**Export** ボタンとコンソールの `export <種類> <名前>` から、開発者ツールのときだけ行えるようにします。取り込みは起動時に読み、テクスチャと同じように当てます。手を加えていない書き出しを含む Mod の zip は拒否する予定です。アニメーションクリップ、フォント、コンパイル済みのシェーダー、ボーン付きのメッシュは対象外です。

コードを書かずにコンポーネントやマテリアルの値を変えるなら、[Overrides](Overrides-ja) と Inspector の **Export as overrides**（[Inspector](Inspector-ja)）があります。どちらも 1.4.0 から入った実験的な機能です。

### Mod 作者向け

```csharp
// 差し替えに呼ぶものはありません。ファイルを同梱するだけです。何があるかを見るには：
foreach (TextureInfo t in AssetCatalog.Textures())
    if (t.MaterialUsers > 0) Log($"{t.Name} {t.Width}x{t.Height} {t.Format}");

// ゲームのテクスチャから自分でマテリアルやスプライトを作ったあとに：
AssetReplacements.ApplyNow();
```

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
| `void SetLanguage(string language)` | その言語のフォントを先頭にする（中国語のテキストが日本語のフォントではなく中国語のフォントで出るように）。ほかが追加した代替フォントはその後ろに残る。Assets 1.1.1 からは、言語をクラッシュレポートのセッション記録にも書くので、クラッシュレポートの窓がその言語で表示される |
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
