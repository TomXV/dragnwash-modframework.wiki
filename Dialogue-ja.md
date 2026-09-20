[English](Dialogue) | 日本語

ライブラリ **Dialogue**、`DragNWash.ModFramework.Dialogue.dll`、名前空間 `DragNWash.ModFramework.Dialogue` です。これから表示される台詞や選択肢を、Yarn の台詞 ID・話者・ノードつきで受け取れます。また、ゲームの更新で本文が変わった台詞について、Mod が自分のデータを見つけ直す手助けをします。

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
| `string Speaker` | スクリプトに書かれた話者の名前（`Ryan`）。なければ null。ゲームのスクリプトはほとんどの台詞に話者を書いていないので、ほぼすべての台詞で空になる。下の `SpeakerGuess` を参照 |
| `string Text` | 名前を除いたテキスト |
| `string FullText` | スクリプトどおりの名前つきテキスト（`Ryan: Hello`） |
| `IReadOnlyList<string> Metadata` | Yarn のタグ（例：`lastline`） |
| `string Node` | 分かる場合は Yarn のノード |
| `TMP_Text Component` | テキストが入るコンポーネント |
| `bool IsOption` | プレイヤーが選べる選択肢なら true |
| `bool IsAvailable` | 選択肢のとき、打ち消し線で選べない状態なら false |

### 誰の台詞か：SpeakerGuess

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

Dialogue 1.2.0 で、`DialogueLine` に 2 つのプロパティが加わります。

| プロパティ | 意味 |
|---|---|
| `string SpeakerGuess` | 誰の台詞か。スクリプトに話者が書いてあれば `Speaker`、なければノード名からの推測（最初の `_` より前。`Ryan_1_intro` なら Ryan）、選択肢なら `Kobold`（プレイヤー）。手がかりがなければ null |
| `string SpeakerFrom` | 推測の出どころ：`script`、`node`、`option`、または null |

## 特定の台詞を変える

テキストの変更には [Text](Text-ja) を使い、書き換え処理の中で `TryGetLine` を使ってどの台詞かを確かめます。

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

## 台詞の安定したキー

> **実験的な機能です。** Dialogue ライブラリ 1.1.0（2026-09-17 リリース）から入っています。

台詞について何かを覚えておく Mod（翻訳、しおり、チャプターの目印）は、ゲームの更新のあとで同じ台詞を見つけ直す必要があります。英文そのものをキーにすると、わずかな修正で壊れます。2026 年 9 月 14 日の更新では 24 行の誤字が直され、その全部の翻訳が英語に戻りました。Yarn の台詞 ID だけをキーにすると、開発元が ID を振り直したときや台詞を作り直したときに壊れます。`LineKey` と `LineResolver` は 4 種類のキーを持ち、強い順に試します。

### キー

`LineKey` が計算し、リポジトリの [`tools/linekeys.py`](https://github.com/TomXV/dragnwash-modframework/blob/main/tools/linekeys.py) も同じ定義で同じものを計算します。どのキーにも本文は含まれないので、キーをリポジトリに入れてもゲームの台本は配布されません。

| キー | 定義 | 耐えられる変化 |
|---|---|---|
| 台詞 ID | Yarn の `line:xxxxxxxx` タグ。`DialogueLine.LineId` の値 | 本文のどんな修正にも |
| ハッシュ | コンポーネントが受け取った UTF-8 の本文（タグ込み）の SHA-256 の先頭 16 桁 | なし。翻訳パックが使っているキー |
| 正規化ハッシュ | 正規化した本文のハッシュ。`<タグ>` を外し、ASCII の英字を小文字にし、英数字と空白以外を落とし、連続する空白を 1 つにする | 記号、大文字小文字、空白、TextMeshPro のタグの修正 |
| 指紋 | 正規化した本文の 64 ビット SimHash。3 文字ずつの窓を FNV-1a 64 でハッシュし、ビットごとに投票する | 小さな修正。似た本文は数ビットしか離れない（`LineKey.Distance`） |

Yarn の台詞 ID は、コンパイラが台本ファイルに一度だけ書き込むタグです。開発元が本文を直しても残ります。変わるのは、台詞を作り直したときや、台本のタグを振り直したときだけです。

### 台詞の解決

`LineResolver` は Mod の記録（`LineRecord`：上のキー、台詞を見たノードと話者、任意のペイロード）を持ち、`Resolve(line, displayedText)` に答えます。

1. **台詞 ID。** ID が一致する記録があれば、それを採ります。記録のハッシュが画面の本文と違えば `NeedsReview` を立てます。本文が変わったので、Mod のデータが古いかもしれません。
2. **ハッシュ。** 表示される本文そのもの。
3. **正規化ハッシュ。** 一致する記録が 1 つだけのとき。「Yes.」のように複数の台詞が共有する本文は、推測しません。
4. **あいまい照合。** 同じノードの記録の中で（ノードが不明なら全記録、ノードに記録がなければ照合しない）、指紋が一番近いものを採ります。条件は、10 ビット以内、その近さのものが 1 つだけ（同点は話者で絞り、それでも決まらなければ拒否）、両方とも正規化後 12 文字以上。`NeedsReview` を立てます。

それ以外は null です。間違った台詞を出すより、何も出さないほうを選びます。

### 数字の根拠

ゲームの 1,839 行の台詞について、ゲーム自身のデータをローカルで使って測りました（リポジトリには結果だけを置いています）。

- 9 月 14 日の更新をまたいで、消えた台詞 ID は 0 件、ID は同じで本文が変わった台詞は 24 件でした。台詞 ID だけで 24 件すべての翻訳が保てた計算です。
- ランダムな 300 行に 3 種類の修正（1 文字の誤字、記号、大文字小文字）を加えたところ、正規化ハッシュと指紋で 68% / 93% / 91% を復元できました。残りは、短すぎるか曖昧として拒否しました。**別の台詞に誤って当てた例は 0 件でした。**

### 使い方

```csharp
var resolver = new LineResolver();
// データファイルから：ツールが書いたキーと、その台詞について覚えておくもの。
resolver.Add(new LineRecord { LineId = "line:6046bedf", Hash = "84f325bca745e504", NormalizedHash = "…", Fingerprint = 0x…, NormalizedLength = 10, Node = "Ryan_1_intro", Speaker = "Ryan", Payload = "素晴らしい！" });

GameDialogue.LineShowing += line =>
{
    LineMatch match = resolver.Resolve(line, line.FullText);
    if (match != null)
    {
        Use((string)match.Record.Payload);
        if (match.NeedsReview) Log($"{line.LineId}: 本文が変わっています。翻訳を確認してください");
    }
};
```

画面で見た本文から記録を作るには `LineResolver.RecordFor(text, lineId, node, speaker, payload)` を使います。すべてのキーを計算します。ゲームの外では `python tools/linekeys.py "本文"` が同じキーを出し、`python tools/linekeys.py --check` が Python を `ci/linekey-vectors.json` と照合します。リポジトリの CI では C# 側も同じベクターで確認しています。

## 読み取りの操作

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

Dialogue 1.2.0 は、[操作の登録簿](Operations-ja) に 2 つの読み取りの操作を登録します。Console の `op` コマンドで実行できます。

| 操作 | 返すもの |
|---|---|
| `dialogue.current` | 今の会話：会話が進んでいるか（`running`）、そのノード、選択肢が画面に出ているか（`options_showing`）、最後に出た台詞、このゲームのビルドでライブラリが台詞と選択肢を受け取れるか（`hooks`） |
| `dialogue.recent` | このセッションで最近出た台詞と選択肢（最大 100 件を保持）。古い順で、それぞれ種類、台詞 ID、ノード、話者、話者の出どころ、本文つき。引数は `text`（それを含む台詞だけ）と `max`（1〜100。省略すると 20） |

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
- ゲームのスクリプトの文章を Mod やリポジトリに含めること。台詞は `LineId` か、上の安定したキーで指定してください
