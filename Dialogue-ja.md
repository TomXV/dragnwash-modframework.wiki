[English](Dialogue) | 日本語

ライブラリ **Dialogue**、`DragNWash.ModFramework.Dialogue.dll`、名前空間 `DragNWash.ModFramework.Dialogue` です。これから表示される台詞や選択肢を、Yarn の台詞 ID・話者・ノードつきで受け取れます。

```csharp
[BepInDependency(GameDialogue.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## イベント

```csharp
GameDialogue.NodeStarted += node => Logger.LogInfo($"Node {node}");

GameDialogue.LineShowing += line =>
    Logger.LogInfo($"{line.LineId} {line.Speaker}: {line.Text}");

GameDialogue.OptionShowing += option =>
    Logger.LogInfo($"Option {option.LineId} available={option.IsAvailable}: {option.Text}");
```

ハンドラーはテキストが出る直前に呼ばれます。1 つが例外を出してもログに出るだけで、ほかのハンドラーは呼ばれます。

### DialogueLine

| プロパティ | 意味 |
|---|---|
| `string LineId` | Yarn の台詞 ID（例：`line:6046bedf`）。言語が変わっても、誤字修正だけのゲームのアップデートでも変わらない |
| `string Speaker` | スクリプトに書かれた話者の名前（`Ryan`）。なければ null |
| `string Text` | 名前を除いたテキスト |
| `string FullText` | スクリプトどおりの名前つきテキスト（`Ryan: Hello`） |
| `IReadOnlyList<string> Metadata` | Yarn のタグ（例：`lastline`） |
| `string Node` | 分かる場合は Yarn のノード |
| `TMP_Text Component` | テキストが入るコンポーネント |
| `bool IsOption` | プレイヤーが選べる選択肢なら true |
| `bool IsAvailable` | 選択肢のとき、打ち消し線で選べない状態なら false |

## 特定の台詞を変える

テキストの変更には [[Text|Text-ja]] を使い、書き換え処理の中で `TryGetLine` を使ってどの台詞かを確かめます。

```csharp
GameText.AddRewriter(MyMod.Guid, context =>
{
    if (GameDialogue.TryGetLine(context.Component, context.Source, out DialogueLine line)
        && line.LineId == "line:6046bedf")
    {
        context.Text = "Hello there!";
    }
});
```

`TryGetLine` は、コンポーネントがまだその台詞（名前つき・名前なし、打ち消し線つき）を表示している間だけ一致します。その後にコンポーネントが表示するテキストには一致しません。

## そのほかのメンバー

| メンバー | 意味 |
|---|---|
| `const string Guid` | `"com.tomxv.dragnwash.modframework.dialogue"` |
| `const string Version` | ライブラリのバージョン |
| `bool LinesAvailable` | 台詞のフックが入っていれば true |
| `bool OptionsAvailable` | 選択肢のフックが入っていれば true |
| `string CurrentNode` | 直近に始まった Yarn のノード。なければ null |

## やめてほしいこと

- Yarn Spinner の台詞や選択肢の表示部品に自分でパッチを当てること
- ゲームのスクリプトの文章を Mod やリポジトリに含めること。台詞は `LineId` で指定してください
