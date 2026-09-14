[English](Text) | 日本語

ライブラリ **Text**、`DragNWash.ModFramework.Text.dll`、名前空間 `DragNWash.ModFramework.Text` です。ゲームが表示する前の TextMeshPro のテキストをすべて見て、置き換えられます。複数の Mod がテキストを書き換えられ、順番に実行されます。

```csharp
[BepInDependency(GameText.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## テキストを書き換える

```csharp
private IDisposable _rewriter;

private void Awake()
{
    _rewriter = GameText.AddRewriter(MyMod.Guid, context =>
    {
        if (context.Text == "New Game")
        {
            context.Text = "Start Washing";
        }
    });
}

private void OnDestroy() => _rewriter?.Dispose();
```

- 書き換え処理は、ゲームが設定する **すべての** テキストで呼ばれます。辞書を引く程度の軽い処理にし、すべての文字列に正規表現をかけるようなことは避けてください
- `order`（既定 0）で実行順を決めます。小さいほうから実行されます。後の処理は前の処理が変えた `context.Text` を受け取り、`context.Source` はいつもゲームが設定したテキストです
- 書き換え処理で例外が起きると、GUID つきでログに出て、テキストは元のままになります

### TextContext

| プロパティ | 意味 |
|---|---|
| `TMP_Text Component` | テキストが入るコンポーネント |
| `string Source` | 書き換え前の、ゲームが設定したテキスト |
| `string Text` | 表示されるテキスト。代入すると変わる |
| `bool FromPrefab` | プレハブに入っていて、コードからは設定されていないテキスト（メニューやラベル）なら true |
| `bool IsRefresh` | `RefreshAll` でもう一度適用しているときは true |

## 変更をもう一度適用する

書き換えの前提が変わったとき（プレイヤーが言語を変えた、設定が切り替わったなど）に呼びます。

```csharp
GameText.RefreshAll();   // メインスレッドからのみ
```

画面上のすべてのテキストについて、ゲームが設定したテキストからすべての書き換え処理をやり直します。

## そのほかのメンバー

| メンバー | 内容 |
|---|---|
| `const string Guid` | `"com.tomxv.dragnwash.modframework.text"` |
| `const string Version` | ライブラリのバージョン |
| `bool IsAvailable` | このゲームのビルドでフックが入っていれば true |
| `bool TryGetSource(TMP_Text component, out string source)` | コンポーネントにゲームが最後に設定した、書き換え前のテキスト |

## やめてほしいこと

- `TMP_Text.text` や `SetText` などに自分でパッチを当てること。そこは共有のフックで、2 つ目のパッチはほかのすべての Mod が見る結果を変えてしまいます
- 同じ台詞が何か所にも出てくるのに、英文だけで判定して書き換えること。[[Dialogue|Dialogue-ja]] の `TryGetLine` と組み合わせて、どの台詞かを確かめてください
