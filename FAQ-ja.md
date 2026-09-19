[English](FAQ) | 日本語

## プレイヤー向け

**フレームワークをダウンロードする必要はありますか？**
ふつうはありません。必要とする Mod が一緒に入れます。[プレイヤー向け](For-players-ja) 参照。

**入っているかはどう分かりますか？**
タイトル画面のビルド番号の上に「Drag'n Wash ModFramework &lt;バージョン&gt;」と読み込んだ Mod の数が出ます。

**Mod をオフにしたのに動いています。**
オン・オフは、次にゲームを起動したときに反映されます。

**別のウィンドウに切り替えて戻ると、ゲームが固まります。**
DirectX 12 でウィンドウモードが **排他的フルスクリーン** のときに起きる、ゲームの描画処理の問題です。Windows が排他的フルスクリーンを解除・再開する間に止まります。起動オプションに `-force-d3d11` を入れる（確認済み）か、**排他的フルスクリーン** ではなく **フルスクリーン** にしてください。詳しくは [Drag'n Wash Localization の README](https://github.com/TomXV/dragnwash-localization/blob/main/README.ja.md#排他的フルスクリーンで画面を切り替えると固まる場合windows) を見てください。

**Windows でゲームが落ちます。**
フレームワーク 1.3.0 からは、落ちたあとに窓が開いて、何が起きたかを知らせます。レポートは `BepInEx/CrashReports` に残ります（[クラッシュレポート](Crash-reports-ja)）。`BepInEx/LogOutput.log` も見てください。Windows on ARM では起動オプションに `-force-d3d11` を入れてください。特定の Mod が原因なら、Mod を 1 つずつオフにして確かめてください。

**F1 の窓を開くには？ Inspector を使えるようにするには？**
**Developer tools**（開発者ツール）をオンにしてください：Options → Mods → Drag'n Wash ModFramework → Developer tools。そのあと F1 でツールの窓が開きます。Inspector は、Mod が配るインストーラーには入っていません（Drag'n Wash Localization にも入っていません）。フレームワークのリリースの zip から `BepInEx/plugins/DragNWash.ModFramework.Inspector` のフォルダーを、ゲームの `BepInEx/plugins` にコピーしてください。詳しい手順は [Inspector](Inspector-ja) にあります。

**Steam Deck で動きますか？**
はい、Linux 版の BepInEx で動きます。Mods 画面と F1 ウィンドウは、ボタンとトラックパッドで操作できます。

**macOS で動きますか？**
今は動きません。BepInEx の読み込み部分（Doorstop）が、macOS 版のゲームの Unity 6.3 にまだ対応していません。

**ゲームのファイルは書き換わりますか？**
いいえ。BepInEx が実行時に Mod を読み込みます。Steam でゲームファイルの整合性を確認しても BepInEx や Mod は消えず、Mod をアンインストールすればゲームは元のままです。

**公式のものですか？**
いいえ。非公式のファン制作物で、Gator Dragon Games とは関係ありません。

## Mod 作者向け

**なぜテクスチャを `Awake` で読み込む必要があるのですか？**
このバージョンの Unity では、Direct3D 12 でフレームの表示中にテクスチャやフォントアトラスをアップロードすると落ちることがあるためです（UUM-140564）。[Assets](Assets-ja) 参照。

**Harmony はまだ使えますか？**
はい、フレームワークが扱っていないゲームのコードには使えます。先に `GameHooks.Require` で対象を確かめ、フレームワークがフックしている場所にはパッチを当てないでください（[ほかの Mod と一緒に動かす](Playing-well-with-others-ja)）。

**フレームワークの更新で自分の Mod は壊れますか？**
同じメジャーバージョンの間は壊れません。1.0.0 以降、公開 API の互換性を壊す変更は 2.0.0 でだけ行い、ライブラリはそれぞれ独自にバージョンを上げます。[CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md) 参照。

**ゲームの更新で自分の Mod は壊れますか？**
壊れにくくなります。フレームワークが自分のフックについてはゲームの変更に追従します。自分で当てるパッチは `GameHooks.Require` を使えば、メソッドがなくなってもゲームが落ちずに 1 つの機能が止まるだけで済みます。確認済みのゲームのビルドは [GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md) にあります。

**自分の Mod にフレームワークを同梱してよいですか？**
はい、MIT ライセンスです。リリースのファイルを変更せずに同梱し、より新しいバージョンがすでに入っていればインストーラーで上書きしないようにしてください（Drag'n Wash Localization のインストーラーがそうしています）。

**ゲームの文章や画像をリポジトリに入れてよいですか？**
いいえ。台詞は台詞 ID で指定し、ゲーム由来のものはプレイヤーに用意してもらってください。

**どこで質問できますか？**
GitHub の [Issue](https://github.com/TomXV/dragnwash-modframework/issues) へどうぞ。
