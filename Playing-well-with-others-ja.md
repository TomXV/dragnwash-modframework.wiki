[English](Playing-well-with-others) | 日本語

フレームワークの第一の原則は **すべての Mod が一緒に安全に動くこと** です。このページは [GUIDE.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.ja.md) のルールの要約で、詳しくはそちらを参照してください。

## ルール

1. **フレームワークがフックしている場所にパッチを当てない。** テキスト（`TMP_Text`）、会話の表示部品、Options 画面の設定一覧、`GUI.Button`、ゲームのカーソルロックには共有のフックが 1 つずつあります。代わりに [Text](Text-ja)、[Dialogue](Dialogue-ja)、[中核 API](Core-API-ja)（`GameOptions`）、[Tool window](Tool-window-ja) を使ってください
2. **パッチを当てる前に確かめる。** 自分でパッチを当てるゲームのメソッドは、先に `GameHooks.Require` を呼び、失敗したらその機能を止めます（[中核 API](Core-API-ja)）
3. **ゲームに例外を投げない。** Harmony のパッチは `try`/`catch` で囲んでログに出します。フレームワークのコールバックはすでに分離されていて、例外は GUID つきでログに出て、ほかの Mod は動き続けます
4. **Direct3D 12 では、テクスチャ、フォント、バンドルを起動時に読み込む**（[Assets](Assets-ja)）
5. **ほかの Mod のサービスを置き換えない。** `Services.Register` は 2 つ目の提供元を登録しません。`Services.TryGet` で取得し、ない場合にも対応してください
6. **ほかの Mod の土台になるなら、公開 API にゲームの型を出さない**
7. **ゲームのファイルを配布しない。** アセット、スクリプトの文章、ゲームの DLL をリポジトリやリリースに入れないでください
8. **開発者向けの機能は開発者ツールのスイッチの後ろに置く**（`DeveloperTools.Enabled`）。プレイヤーにはオフです
9. **ゲームのイベントは `GameEvents` から受け取る**（[GameEvents](Game-events-ja)）。1 つの処理が失敗しても、ほかは止まりません
10. **リロードに頼る前に、そう宣言する**（`ModInfo.Reloadable`）
11. **外と通信する前に、そう申告する。** 接続するホストをすべて `ModInfo.Network` に並べ、プレイヤーについての情報は本人がオンにしてから送ります（[外と通信する Mod](Going-online-ja)）

## 競合（Conflict）の意味

起動後、中核がすべての Harmony パッチを調べ、複数の Mod がパッチを当てているゲームのメソッドを見つけます。それを `BepInEx/LogOutput.log` に書き出し、

```
Game methods patched by more than one mod: ...
```

Mods 画面でその Mod に **Conflict（競合）** の印を付けます。相手の Mod と、どちらかが上書きしうるかも表示します。競合が必ず不具合というわけではありません（同じメソッドへの 2 つの postfix は共存できます）が、2 つの Mod を一緒に入れておかしくなったときに最初に見る場所です。

解消するには、パッチをそのものの共有フックに移すか、別のメソッドにパッチを当ててください。

## ライブラリを作る

ライブラリは、ほかの Mod が依存する普通の BepInEx プラグインです。

- 中核に依存し、`IsLibrary = true` で登録する
- 独自の GUID とバージョンを持ち、セマンティックバージョニングに従う
- ゲームへのフックは 1 回だけにし、Mod が明示的な順番でそのフックに登録できるようにする
- パッチを当てる対象はすべて `GameHooks.Require` で確かめ、`IsAvailable` を公開する
- Mod ごとのコールバックを独立して呼ぶ：例外を受け止め、その Mod の GUID つきでログに出し、次に進む
- ゲームの型に触るものは `internal` にし、API は独自の型か `Services` で提供する

## 公開する前に

- 自分の Mod とフレームワークだけで試し、次にほかの Mod と一緒に試して、競合の一覧を見る
- Direct3D 12（Windows の既定）で試し、できれば Steam Deck でも試す
- Mods 画面で自分の Mod をオフにして再起動し、無くてもゲームが動くことを確かめる
- 中核と使うすべてのライブラリに `[BepInDependency]` を付ける。新しいバージョンが必要なら最低バージョンも書く：`[BepInDependency(GameText.Guid, "1.0.0")]`
