[English](Operations) | 日本語

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

**Operations**（操作の登録簿）は、各ライブラリや Mod にできることを、名前と素朴な引数で呼べるようにする、中核（`DragNWash.ModFramework`、クラス `Operations`）の登録簿です。[Console](Console-ja) の `op` コマンドと、[Bridge](Bridge-ja) の MCP のツール（この PC の AI クライアント、Claude Code・VS Code・Cursor がゲームを読むためのもの）は、どちらもこれを使います。中核が持つのは登録簿だけで、操作はそれぞれのライブラリが自分で登録します。

設計：[docs/API_PLAN.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/API_PLAN.ja.md)（第 1 段階）

## 操作とは

| 部分 | 意味 |
|---|---|
| **名前** | `library.noun.verb`。小文字で空白なし：`inspector.member.get`、`saves.flags.list` |
| **説明** | 何をするかの 1 行。人と AI クライアントのため |
| **引数** | それぞれに名前、型（`String`、`Number`、`Boolean`）、必須かどうか、説明、決まった値しか受け付けないときはその選択肢 |
| **種類** | `Read`（何も変えない）か `Write`（ゲームの中の何かを変える） |
| **戻り値** | 何を返すかの 1 行 |
| **持ち主** | 登録した Mod の GUID |

ベクトルと色は、[Inspector](Inspector-ja) の行と同じ書き方のテキストで渡します。

## 登録する

```csharp
Operations.Register(MyMod.Guid, "mymod.items.list", "The items my mod knows, optionally only those whose name contains a text.",
    OperationKind.Read, "a list of { name, count }",
    args =>
    {
        string filter = args.String("filter");
        int max = args.Int("max", 20);
        return Items(filter, max);   // リスト、辞書、文字列、数値、true/false
    },
    Operations.Parameter("filter", OperationType.String, "Only names that contain this."),
    Operations.Parameter("max", OperationType.Number, "At most this many (20 when left out)."));
```

- `Operations.Register(ownerGuid, name, description, kind, returns, run, params parameters)` は `Operation` を返します。名前がすでに使われていれば `null` を返し、誰が使っているかをログに書きます。大文字や空白を含む名前は例外になります。
- `Operations.Parameter(name, type, description, required = false, params choices)` で引数を作ります。選択肢を渡すと、その値だけを受け付けます（大文字・小文字は区別しません）。
- 関数は `OperationArgs` を受け取ります：`Has(name)`、`String(name, fallback)`、`Number(name, fallback)`、`Int(name, fallback)`、`Bool(name, fallback)`。
- 返すのは素朴な値です：`null`、文字列、数値、`true`/`false`、そしてそれらのリストと、キーが文字列の辞書。それ以外はテキストにして書きます。失敗させるときは、メッセージつきで例外を投げます。
- ほかの Mod とぶつからないよう、操作の名前は自分の Mod の名前で始めます（`mymod.…`）。

## 探す・呼ぶ

- `Operations.All`：すべての操作を名前順に。`Operations.Find(name)`：1 つ、なければ `null`。
- `Operations.CallNow(name, args, caller)`：いま呼びます。メインスレッド専用で、`OperationResult`（`Ok`、`Value`、`Error`、`ToJson()`）を返します。
- `Operations.Call(name, args, caller, done)`：どのスレッドからでも呼べます。次のフレームにメインスレッドで動き、結果はそこで `done` に渡ります。
- `caller` は、誰が呼んだか（`"console"`、`"mcp:<クライアント>"`）をログに残すための名前です。
- 引数は、操作が動く前に引数の定義と照らし合わせます。必須の引数がない、知らない名前がある、型が違う、はエラーです。引数の型に合わせて、テキストを数値や true/false に変えます。
- `Operations.ToJson(value, indented)` で、結果を JSON にします。

## すべての呼び出しに共通のきまり

- **メインスレッド。** Unity のオブジェクトはメインスレッドでしか触れないので、誰が呼んでも操作はそこで動きます。
- **結果の上限。** JSON で 200,000 文字（`Operations.MaxResultChars`）を超える結果はエラーになり、範囲を絞るよう求めます。
- **ログ。** すべての呼び出しを、誰が呼んだか、引数、うまくいったかどうかとともにログに残します。書き換える操作は Info、読む操作は Debug です。誰が呼んだかは、操作の側からは `OperationArgs.Caller` で読めます。
- **書き換えを元に戻す。** 書き換える操作は `OperationArgs.TakeBack(label, undo, before, after)` で戻し方を渡し、登録簿はそれを `Operations.Written` で知らせます。[Inspector](Inspector-ja) の History に「ほかの Mod が変えたもの」が並ぶのは、これを聞いているからです。`undo` を `Func<bool>` で書くと「本当に戻したか」を返せます（オブジェクトが無くなっていた、誰かがあとから書き換えていた、など）。数える側は、試した回数ではなく戻した件数を数えられます。
- **持ち主。** Mod を読み直したり外したりすると、その Mod の操作も消えます。
- **誰が呼べるか。** `Register` の直後に `Operation.Audience` を設定すると、その操作をどの入り口に出すかを決められます。`Console`（F1 のウィンドウ）、`Page`（この PC の Bridge のページ）、`Mcp`（AI クライアント）、`Graphs`（データ Mod の[グラフ](Graphs-ja)）です。初期値は 4 つすべての `Anyone` です。ゲーム自身のコードを見せるものは `Console | Page`（[コードグラフ](Code-graph-ja)）で、エディター自身の操作も、書き込みを含めて `Console | Page` です。
- **MCP。** Bridge が AI クライアントに出すのは、読む操作のうち `Mcp` を含むものだけです。書き込みは、誰が求めても出しません。

## Console の `op`

[Console](Console-ja)（[Tool window](Tool-window-ja) ライブラリ）で使えます。

| コマンド | 内容 |
|---|---|
| `op` | すべての操作の一覧。書き換えるものには `[write]` |
| `op help <name>` | 1 つの説明：種類、持ち主、引数ごとの型、戻り値 |
| `op <name> key=value ...` | 実行して、結果を JSON で表示（リストは 1 行に 1 つ） |

名前と引数は **Tab** で補完できます。

```
op inspector.objects.find text=Light max=10
op saves.flags.list slot=1 filter=intro
```

## フレームワークが登録する操作

`bridge.page.open` のほかは、すべて読む操作です。

| ライブラリ | 操作 | 引数 | 返すもの |
|---|---|---|---|
| 中核 | `mods.list` | | Mods 画面の Mod：guid、名前、バージョン、読み込み済みか、次の起動でオンか、ライブラリか、作者、説明 |
| 中核 | `mods.network` | | このセッションで Mod がつないだ先と、それぞれ申告済みか |
| 中核 | `game.info` | | フレームワーク・Unity・グラフィックスのバージョン、Direct3D 12 かどうか、OS、画面、開発者ツール |
| 中核 | `scene.list` | | アクティブなシーン、読み込まれているシーン、ゲームのビルドにあるすべてのシーン |
| Tool window | `log.read` | `max`、`source`、`level` | Console の最新の行：時刻、レベル、出どころ、テキスト |
| Inspector | `inspector.objects.find` | `text`（必須）、`max` | 名前にそのテキストを含むオブジェクト：パス、シーン、有効か |
| Inspector | `inspector.objects.children` | `path` | オブジェクトの子。パスがなければ一番上のオブジェクト |
| Inspector | `inspector.components.list` | `path`（必須） | オブジェクトのコンポーネントを順に、同じ型の中での番号つきで |
| Inspector | `inspector.member.get` | `path`、`component`（どちらも必須）、`index`、`member`、`private` | コンポーネントのメンバーを Inspector の表示どおりに、または 1 つのメンバー |
| Inspector | `inspector.selection.get` | | Inspector で選ばれているもの |
| Inspector | `code.graph` | `method`（必須）、`stub` | ゲームのメソッドをブロックと分岐で（ページ専用） |
| Inspector | `code.type` | `type`（必須） | 型のメソッドをまとまりごとに、その間の呼び出しとともに（ページ専用） |
| Inspector | `code.callers` | `method`（必須） | そのメソッドを呼ぶメソッド（ページ専用） |
| Inspector | `code.search` | `text`（必須）、`max` | 名前にそのテキストを含む型とメソッド（ページ専用） |
| Inspector | `code.stats` | | コードの索引の大きさ（ページ専用） |
| Assets | `assets.textures.list` | `filter`、`max` | メモリにあるテクスチャと大きさ |
| Assets | `assets.materials.list` | `filter`、`max` | 読み込まれているマテリアルと、そのシェーダーとテクスチャ |
| Assets | `assets.meshes.list` | `filter`、`max` | 読み込まれているメッシュと、頂点数・サブメッシュ数 |
| Assets | `assets.replacements.list` | `filter` | Mod が入れているテクスチャの差し替え：テクスチャ、Mod、言語、ファイル |
| Assets | `assets.fonts.language` | | フォントを用意している言語 |
| Dialogue | `dialogue.current` | | 動いているノード、台詞か選択肢が出ているか、最後の台詞 |
| Dialogue | `dialogue.recent` | `text`、`max` | このセッションで出た最近の台詞と選択肢（100 件まで）、話し手つき |
| Text | `text.rewriters` | | ゲームのテキストを書き換える Mod を、動く順に |
| Text | `text.shown` | `text`（必須）、`max` | 画面のテキスト：ゲームが設定したものと、表示されているもの |
| Flags and saves | `saves.list` | | セーブスロットと、そのレベル、履歴のコピーの数 |
| Flags and saves | `saves.flags.list` | `slot`（必須）、`filter` | スロットのイベントフラグと、フラグカタログの説明 |
| Flags and saves | `saves.flags.get` | `slot`、`id`（どちらも必須） | 1 つのイベントフラグ |
| Bridge | `bridge.page.open`（書き換え） | `focus` | この PC の Bridge のページを、サインインした状態で開く |
| Overrides | `objects.writes` | | このセッションで Overrides ライブラリが変えたもの、誰が頼んだか、同じところを変えた別の Mod（`main` のみ、未リリース） |

`main` にあってまだリリースしていないもの：[Overrides](Overrides-ja) ライブラリの[グラフ](Graphs-ja)向けの書き込み 3 つ（`objects.member.set`、`objects.material.set`、`objects.active.set`）と、Graphs ライブラリの `graphs.*`（ページのエディター専用で、ほかからは見えません）。

各引数の説明と範囲は、Console の `op help <name>` で見られます。
