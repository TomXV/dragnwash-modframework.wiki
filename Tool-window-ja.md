[English](Tool-window) | 日本語

ライブラリ **Tool window**、`DragNWash.ModFramework.ToolWindow.dll`、名前空間 `DragNWash.ModFramework.ToolWindow` です。開発・デバッグ用ツールのための、ゲーム内の共通ウィンドウです。**F1** で開き（キーはプレイヤーが設定で変えられます）、Mod ごとにタブを足せます。中核 1.2.0 からは、**Developer tools**（Options → Mods → Drag'n Wash ModFramework）がオンのときだけ開きます。Mod を入れただけの人がこの窓を見ることはなく、`Open` も断られてログに 1 行出るだけです。

```csharp
[BepInDependency(ToolWindow.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

ウィンドウは Unity の IMGUI で描きます。このゲームで IMGUI を使うときに難しいところはライブラリが引き受けます。ゲームパッドがあるとゲームがロックするカーソルの解放、ウィンドウ上のクリックやドラッグがゲームに届かないようにすること、ゲームパッドや Steam Deck のトラックパッドの押下をクリックに変えること、スティックでのスクロール、システムにあれば日本語や中国語の文字を持つフォントでの描画です。Steam Deck やゲームパッドでは、ウィンドウ上の押下を本物の左ボタン、スティックを本物のホイール、十字キーを本物の矢印キーとしてシステムに送り返します。そのため入力欄・ドラッグ・スライダー・スクロールバーも、矢印キーでたどる一覧も、そこで同じように使えます（`main` にあり、まだリリースしていません）。

## タブを足す

```csharp
private IDisposable _tab;
private Vector2 _scroll;

private void Awake()
{
    _tab = ToolWindow.AddTab(MyMod.Guid, "My Mod", DrawTab, order: 200);
}

private void DrawTab(Rect area)
{
    var styles = ToolWindow.Styles;
    GUI.Label(new Rect(area.x, area.y, area.width, ToolWindow.RowHeight), "Scrub speed", styles.Label);

    if (GUI.Button(new Rect(area.x, area.y + ToolWindow.RowHeight + 8, 160, ToolWindow.RowHeight), "Reset", styles.Button))
    {
        ResetSpeed();
        ToolWindow.ShowNotice("Speed reset.");
    }
}

private void OnDestroy() => _tab?.Dispose();
```

- `draw` は `OnGUI` から、ウィンドウ座標でのタブの内容領域を渡されて呼ばれます
- タブは `order` の順、同じなら追加した順に並びます。タイトルは短い ASCII にしてください
- `draw` で例外が起きると GUID つきでログに出て、ウィンドウを壊さずにタブにエラーが表示されます
- `GUI.skin` ではなく `ToolWindow.Styles`（`Label`、`MutedLabel`、`WrappedLabel`、`LogLabel`、`Button`、`SelectedButton`、`TextField`）を使ってください。スタイルは描画コールバックの中でだけ有効です

## ASCII 以外の文字と Direct3D 12

Direct3D 12 では、ウィンドウのフォントがまだ描いていない文字を描くとテクスチャがアップロードされ、ゲームがフレームを表示している最中のアップロードでゲームが落ちることがあります（Unity UUM-140564）。タブで描く ASCII 以外の文字は、描画コールバックではなく `Awake` か `Update` で準備してください。

```csharp
ToolWindow.PrepareCharacters("スクラブ速度");
```

[Assets](Assets-ja) のフォントを使う Mod は、準備した文字をそのまま渡せます。

```csharp
GameFonts.CharactersPrepared += () => ToolWindow.PrepareCharacters(GameFonts.PreparedCharacters);
```

`CanDraw(text)` で、フォントにすべての文字があるか分かります。ない文字は `?` で表示されます。

## スクロール

```csharp
ToolWindow.ApplyScroll(view, ref _scroll);   // GUI.BeginScrollView の直前に
_scroll = GUI.BeginScrollView(view, _scroll, content);
// ...
GUI.EndScrollView();
```

## メンバー

| メンバー | 内容 |
|---|---|
| `const string Guid` | `"com.tomxv.dragnwash.modframework.toolwindow"` |
| `bool IsAvailable` / `bool IsOpen` | ウィンドウを表示できるか／開いているか |
| `event Action<bool> OpenChanged` | 開いた・閉じたときに呼ばれる |
| `IDisposable AddTab(string owner, string title, Action<Rect> draw, int order = 0)` | タブを足す |
| `IDisposable AddCommand(string owner, string name, string help, Func<string[], string> run, Func<string[], IEnumerable<string>> complete = null)` | [Console](Console-ja) タブのコマンド（Tool window 1.1.0、実験的） |
| `IDisposable AddOverlay(string owner, Action<Rect> draw)` | 窓が開いている間、窓より先に、窓の矩形を受け取ってゲーム画面に描く（1.1.0、実験的）。[Inspector](Inspector-ja) の枠とギズモ |
| `void BlockGameInput(string owner, bool block)` | その持ち主が true にしている間、ゲームの入力を止める。ピックやゲーム画面でのドラッグに（1.1.0、実験的） |
| `string Drawable(string text)` | いま窓が描ける形の文字列。未準備の文字は `?` に（1.1.0、実験的） |
| `void Open(string tabTitle = null)` / `void Close()` | ウィンドウを（指定のタブで）開く／閉じる |
| `void ShowNotice(string message)` | タブが変わるまで、フッターに 1 行のメッセージを出す |
| `void PrepareCharacters(string characters)` / `bool CanDraw(string text)` | 上記参照 |
| `void Fill(Rect rect, Color color)` | 矩形を塗る |
| `bool ApplyScroll(Rect view, ref Vector2 scroll)` | スティックでのスクロール（実入力を受け付けない環境では十字キーも） |
| `RowHeight`、`Padding`、`PanelColor`、`InsetColor`、`AccentColor`、`MutedColor` | ウィンドウに合うレイアウトと色 |
| `Font`、`FontSize`、`Styles` | ウィンドウが描画に使うもの |

## やめてほしいこと

- 独自の `OnGUI` ウィンドウを開いたり、カーソルの解放やゲームの入力の遮断を自分で行ったりすること。複数の Mod がそれをすると互いにぶつかります
- 自分の開発者向け機能（書き出し、デバッグ用キー）をスイッチの外に置くこと。この窓と同じように `DeveloperTools.Enabled`（[中核 API](Core-API-ja)）を確かめてください
- プレイヤー向けの機能をツールウィンドウにだけ置くこと。ここは開発・デバッグ用です。プレイヤー向けには Mods 画面と Options 画面があります（[中核 API](Core-API-ja)）
