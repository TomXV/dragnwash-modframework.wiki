[English](Playing-well-with-others) | 日本語

フレームワークを使って Drag'n Wash の Mod を作るとき、ほかのどの Mod とも一緒に安全に動くようにするための手引きです。フレームワークがいちばん大事にしているのが **すべての Mod が一緒に安全に動くこと** で、それをコードの上でどう守るかをここに書いています。

以前リポジトリの `docs/GUIDE.ja.md` にあった Mod 作者向けガイドを、このページに移しました。ほかのページが「GUIDE のルール 11」と書いているときは、下のルール 11 のことです。

## 準備

使うフレームワークの DLL を参照して（リポジトリからビルドしても、リリースから取ってきても構いません）、それぞれを依存関係として宣言します。こうしておくと BepInEx がそれを先に読み込み、足りないときはプレイヤーに知らせてくれます。最初のプロジェクトを順を追って作るなら [はじめての Mod](Getting-started-ja) を見てください。

```csharp
[BepInPlugin("com.example.mymod", "My Mod", "1.0.0")]
[BepInDependency(ModFramework.Guid, BepInDependency.DependencyFlags.HardDependency)]
[BepInDependency(GameText.Guid, BepInDependency.DependencyFlags.HardDependency)]
public class MyMod : BaseUnityPlugin
{
    private void Awake()
    {
        ModFramework.Register(new ModInfo
        {
            Guid = "com.example.mymod",
            DisplayName = "My Mod",
            Description = "One or two sentences on what it does.",
            Authors = new[] { "Me" },
            Website = "https://github.com/me/mymod",
            UpdateRepository = "me/mymod",
            IconPath = Path.Combine(Path.GetDirectoryName(Info.Location), "icon.png"),
        });
    }
}
```

`UpdateRepository`（中核 1.1.0 以降）を書いておくと、プレイヤーが使っているものより新しいリリースが GitHub リポジトリにあるとき、Mods 画面がそれを知らせて、リリースページを開けるようにします。リリースのタグはプラグインのバージョン（`v1.2.0` や `1.2.0`）にしてください。テスト版はプレリリースにしておけば、知らせる対象になりません。GitHub でリリースを公開していないなら、書かないでください。

入っているものより新しいライブラリが要るなら、`[BepInDependency(GameText.Guid, "0.1.1")]` のように書けます。そうすると Mods 画面で、ライブラリ名の横にそのバージョンが出ます。

## 何を使うか

| やりたいこと | 使うもの | 代わりにしないこと |
|---|---|---|
| Mod の説明をプレイヤーに見せる | `ModFramework.Register(ModInfo)`（[中核 API](Core-API-ja)） | なし（普通のプラグインも一覧に出ますが、情報が少なくなります） |
| プレイヤーに設定を用意する | BepInEx の `Config.Bind`（Mods 画面が設定ページを作ります）、ゲームの Options 画面には `GameOptions.AddChoice` / `AddToggle` / `AddSlider`（[中核 API](Core-API-ja)） | 独自の設定メニュー |
| 設定の並び順、上級者向けの項目を隠す、表示名、再起動が必要な印 | `ConfigDescription` のタグに `SettingMeta` / `SectionMeta`（実験的、中核 1.2.0。[SettingMeta](Settings-meta-ja)） | なし（省略するとセクション名とキー名の順に並びます） |
| 表示前のテキストを変える | `GameText.AddRewriter`（ライブラリ **Text**。[Text](Text-ja)） | `TMP_Text.text` や `SetText` へのパッチ |
| 表示中の台詞と話者を知る | `GameDialogue.LineShowing`、`OptionShowing`、`TryGetLine`（ライブラリ **Dialogue**。[Dialogue](Dialogue-ja)） | Yarn Spinner の表示部品へのパッチ |
| ゲームの更新で本文が変わった台詞のデータを見つけ直す | `LineKey`、`LineResolver`（ライブラリ **Dialogue**、実験的、Dialogue 1.1.0。[Dialogue](Dialogue-ja) の「台詞の安定したキー」） | 英文だけをキーにする |
| 開発・デバッグ用ツールを足す | `ToolWindow.AddTab`（ライブラリ **Tool window**。[Tool window](Tool-window-ja)） | 独自の `OnGUI` ウィンドウ、カーソルの解放、入力の遮断 |
| 打ち込めるコマンドを用意する、ゲーム内でログを見る | `ToolWindow.AddCommand`、**Console** タブ（ライブラリ **Tool window**、実験的、Tool window 1.1.0。[Console](Console-ja)） | 独自のコンソール |
| ゲームのフォントにない文字を表示する | `GameFonts.Prepare` と `GameFonts.SetLanguage`（ライブラリ **Assets**。[Assets](Assets-ja)） | `TMP_Settings.fallbackFontAssets` への直接の追加 |
| テクスチャやアセットバンドルを読み込む | `GameAssets.LoadTexture`、`GameAssets.LoadBundle`（ライブラリ **Assets**）を `Awake` から | ゲーム中の読み込み |
| ゲームのテクスチャを自分のものに差し替える、何が読み込まれているか見る | Mod フォルダの `assets/textures/<名前>.png`、`AssetCatalog`（ライブラリ **Assets**、実験的、Assets 1.1.0。[Assets](Assets-ja)） | マテリアルのテクスチャを自分で入れ替える |
| セーブスロットやフラグを読み書きする | `GameSaves`、`GameFlags`（ライブラリ **Flags and saves**。[Flags and saves](Flags-and-saves-ja)） | `savegame.dgn` を自分で書き換えること |
| ほかの Mod に API を提供する | `Services.Register<T>` と `Services.Get<T>`（[中核 API](Core-API-ja)） | リフレクションで探させる public static フィールド |
| パッチを当てるゲームのメソッドがまだあるか確かめる | `GameHooks.Require`（[中核 API](Core-API-ja)） | とりあえずパッチを当てること |
| オブジェクト、コンポーネント、マテリアルが何を持っているかを見て、値を試す | **Inspector** タブ（F1。独立したライブラリ、実験的、Inspector 1.0.0）と `Inspector.Inspect(target)`（[Inspector](Inspector-ja)） | 逆コンパイルと、当て推量ごとのビルドし直し |
| シーンの読み込み時、ゲームの起動時、終了時に何かする | `GameEvents.OnSceneLoaded`、`OnGameStarted`、`OnQuitting`（実験的、中核 1.2.0。[GameEvents](Game-events-ja)） | `SceneManager.sceneLoaded` や `Application.quitting` への直接の登録 |

## ルール

1. **フレームワークがフックしている場所にパッチを当てない。** テキスト、会話の表示部品、Options 画面の設定一覧、`GUI.Button`、ゲームのカーソルロックには、共有のフックが 1 つずつあります。同じメソッドに 2 つ目のパッチを当てると、ほかのすべての Mod から見える結果が変わってしまいます。同じゲームのメソッドにパッチを当てている Mod には、Mods 画面で **競合（Conflict）** の印が付きます（下の「競合（Conflict）の意味」を見てください）
2. **パッチの前に確認する。** 自分でゲームのメソッドにパッチを当てたいときは、先にそのメソッドを探してから `GameHooks.Require(自分のGUID, "機能名", method != null, "Type.Method")` を呼びます。ゲームのアップデートでメソッドが消えていたら、その機能は使わずに済ませます。そうすれば Mods 画面に「使えない機能」として出るだけで、ゲームはクラッシュしません。`Require` は Harmony と同じ `"Type:Method"` 形式の文字列 1 つでも受け取れます（`GameHooks.Require(自分のGUID, "機能名", "Yarn.Unity.LinePresenter:RunLine")`）。[Inspector](Inspector-ja) の Code 表示で **Copy** を押すとちょうどこの形でコピーされるので、ゲーム内で見つけた名前をそのまま貼れます。**Patch** ボタンなら、この確認と `[HarmonyPatch]` 属性（名前だけでは曖昧なときは引数の型も）、それに Harmony が渡してくれる引数付きの Prefix と Postfix を、まとめてコピーできます
3. **ゲームに例外を投げない。** Harmony のパッチは `try`/`catch` で囲んで、ログに出すようにします。フレームワークのコールバック（テキストの書き換え、会話イベント、ツールウィンドウのタブ、設定のコールバック）はもう隔離してあって、例外は Mod の GUID 付きでログに出て、ほかの Mod は動き続けます。ただ、その機能は止まります
4. **テクスチャ・フォント・バンドルは起動時に読み込む。** このゲームの Unity のバージョンと Direct3D 12 の組み合わせでは、ゲーム中にテクスチャを作ったりアップロードしたりするとクラッシュすることがあるので（Unity UUM-140564）、`Awake` でやってください。ツールウィンドウのタブで ASCII 以外の文字を描くときは、その文字を `Awake` か `Update` から `ToolWindow.PrepareCharacters` に渡しておきます。詳しくは [Assets](Assets-ja) を見てください
5. **ほかの Mod のサービスを置き換えない。** `Services.Register` は、同じインターフェースに 2 つ目の提供者が来ると断ります。サービスは `Services.TryGet<T>(out var service, 最低バージョン)` で取ってきて、無いときでも動くようにしておきます
6. **公開 API にゲームの型を出さない。** ほかの Mod のためのライブラリなら、自分で作った型を公開します。そうすれば、ゲームがアップデートされても変わるのはライブラリの中身だけで済みます
7. **ゲームのデータをそのまま配布しない。** ゲームから取り出したままのアセット、台本の文章、ゲームの DLL を、リポジトリやリリースに入れないでください。手で作ったものや、手を加えて新しくしたものは [コンテンツの方針](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.ja.md) に従います
8. **開発者向けの機能は、開発者ツールのスイッチの内側に置く。** 書き出しやホットリロード、デバッグ用のキーや窓は、`DeveloperTools.Enabled` が真のときだけ動かします（あとから始まる機能なら `DeveloperTools.WhenEnabled` を使います）。Mod を入れただけの人には見せないためです。Tool window のタブは最初からそうなっています
9. **ゲームの出来事は `GameEvents` から受け取る。** `SceneManager.sceneLoaded` に直接つないだ処理が例外を投げると、そのあとに登録したすべての Mod の処理が止まってしまい、どの Mod のせいかも分かりません。`GameEvents.OnSceneLoaded(自分のGUID, ...)` なら Mod ごとに切り離して呼ぶので、失敗した Mod は Mods 画面に名前つきで出ますし、3 回続けて失敗した処理はそのセッションの間止めます。[GameEvents](Game-events-ja) を見てください
10. **リロードに頼る前に、そう宣言する。** ゲームを動かしたまま Mod がリロードされるのは、`ModInfo.Reloadable = true` にした（または `[ReloadableMod]` を付けた）ときだけです。そう宣言したら、[ゲームを動かしたまま Mod をリロードする](#ゲームを動かしたまま-mod-をリロードする) に書いた約束を守ることになります
11. **外と通信する前に、そう申告する。** Mod がつなぐホストをすべて `ModInfo.Network` に並べて、何のためか、何を送るか、どう止めるかを書きます。これは Mods 画面でプレイヤーに表示されます。プレイヤーについての情報（名前、セーブ、入力した文字、その人を追える ID）は、本人がオンにしてから送ります。申告せずに通信した Mod には、Mods 画面で印が付きます。[外と通信する Mod](Going-online-ja) を見てください

## 競合（Conflict）の意味

起動したあと、中核はすべての Harmony パッチを調べて、複数の Mod がパッチを当てているゲームのメソッドを探します。見つかったものは `BepInEx/LogOutput.log` に書き出し、

```
Game methods patched by more than one mod: ...
```

Mods 画面でその Mod に **Conflict（競合）** の印を付けます。相手がどの Mod か、どちらかがもう一方を上書きするかもしれないかも出ます。競合があるからといって、不具合とは限りません（同じメソッドに postfix が 2 つあっても共存できます）。ただ、2 つの Mod を一緒に入れておかしくなったら、まずここを見てください。

解消するには、パッチをそのためのフレームワークの共有フックに移すか、別のメソッドにパッチを当ててください。

## ゲームを動かしたまま Mod をリロードする

中核 1.2.0 で入った実験的な機能で、開発者ツールがオンの間だけ使えます。ビルドすると、再起動しなくても新しい DLL が動いている版と入れ替わります（`[Developer] WatchMods`、または [Console](Console-ja) の `mods reload <guid>`）。ライブラリはリロードされません。リロードできると宣言した Mod は、次のことを守ります。

- Harmony の ID は自分の GUID（`new Harmony(MyMod.Guid)`）。パッチはこれで見つけて外します
- 自前の static フィールドで抱えず、フレームワーク経由で登録する（`ModFramework.Register`、`AddTab`、`AddCommand`、`AddRewriter`、`GameEvents`、`Services`、`GameOptions`）。フレームワークが知らないものは外せません。ライブラリのイベントにつないだ処理はアセンブリ単位で外れます
- ゲームに渡したもの（コルーチン、`DontDestroyOnLoad` のオブジェクト、ファイルの監視）は `OnDestroy` で片付ける
- `Awake` に、Direct3D 12 でゲームの途中に走らせて危ないこと（テクスチャのアップロード）を置かない。置くなら `GameFonts.RuntimeUploadsAreSafe` で分ける

ビルドを、入っている DLL の隣に `<Mod>.dll.new` として置けば、あとはフレームワークがやります。Windows では動いている DLL を Mono が掴んでいて上書きできないので、ゲームは `.new` からすぐ読み直し、次の起動時にプリローダーのパッチャーがそれを本物の DLL にします。

```xml
<!-- .csproj に。ビルド後に DLL が .dll.new としてゲームへ行き、動いているゲームがそれを読み直します。 -->
<PropertyGroup>
  <GameDir>C:\Program Files (x86)\Steam\steamapps\common\Drag'n Wash</GameDir>
</PropertyGroup>
<Target Name="CopyToGame" AfterTargets="Build" Condition="Exists('$(GameDir)')">
  <Copy SourceFiles="$(TargetPath)" DestinationFiles="$(GameDir)\BepInEx\plugins\$(AssemblyName)\$(AssemblyName).dll.new" />
</Target>
```

古いアセンブリ（Mono はアセンブリを外せないので、リロード 1 回につき数百 KB）と、ゲームがまだ持っている古い版のオブジェクトは残ります。古い版を外す前にリロードが失敗したら、古い版がそのまま動き続けます。外したあとで失敗したときはログにそう出るので、再起動が要ります。詳しくは [Mod の再読み込み](Mod-reload-ja) を見てください。

## ライブラリの作り方

ライブラリは、ほかの Mod が依存する普通の BepInEx プラグインです。作るときは次のようにします。

- 中核に依存し、`IsLibrary = true` で登録します。Mods 画面にライブラリとして表示され、それを必要とする Mod の一覧が出て、オフにする前に確認されます
- 独自の GUID とバージョンを持たせ、セマンティックバージョニングに従います。公開 API を互換性のない形で変えるときはメジャーバージョンを上げます（0.x の間はマイナーバージョンを上げて、変更点を書き残します）
- ゲームへのフックは 1 回だけ、順番が大事なら `Priority.First` で当てて、Mod には順番をはっきり決めて登録してもらいます
- パッチ対象はすべて `GameHooks.Require` で確認し、Mod から分かるように `IsAvailable` を公開します
- Mod のコールバックは 1 つずつ切り離して呼び、例外を捕まえて Mod の GUID 付きでログに出してから、次に進みます
- ゲームの型に触るものは `internal` にし、API は独自の型か `Services` で提供します
- リロードされる Mod があなたのライブラリに登録したものは、`ModReload.Unloading` で外します（[Mod の再読み込み](Mod-reload-ja)）

## テスト

- まず自分の Mod とフレームワークだけで試し、次にほかの Mod と一緒に試します。Mods 画面の **競合** の印と、`BepInEx/LogOutput.log` の「Game methods patched by more than one mod」の行を見れば、ほかの Mod とゲームのメソッドを共有しているかが分かります
- Direct3D 12（Windows の既定）で試し、できれば Steam Deck でも試します
- Mods 画面で自分の Mod をオフにして再起動し、無くてもゲームが動くことを確かめます

## 公開する前に

- 上の [テスト](#テスト) をひととおりやって、競合の一覧に目を通す
- 中核と使うすべてのライブラリに `[BepInDependency]` を付ける。新しいバージョンが要るなら最低バージョンも書く：`[BepInDependency(GameText.Guid, "1.0.0")]`
- 外と通信する Mod なら、つなぐホストがすべて `ModInfo.Network` に入っている（ルール 11）
- ゲームのものをそのまま、リポジトリにもリリースにも入れていない（ルール 7）
