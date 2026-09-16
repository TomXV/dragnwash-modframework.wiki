[English](Settings-meta) | 日本語

> **実験的な機能です。** 中核 1.2.0 から `main` に入っていますが、まだリリースには含まれていません。

Mods 画面（Options → Mods → あなたの Mod → Settings）には、Mod の BepInEx 設定項目がすべて並びます。中核（`DragNWash.ModFramework`）の `SettingMeta` と `SectionMeta` で、その見せ方を決められます。表示名、並び順、上級者向けかどうか、変更に再起動が要るか、そしてセクションについても同じことです。どれも必須ではありません。何も付けなければ、セクション名とキー名の順に並びます。

## 使い方

項目の `ConfigDescription` のタグにインスタンスを入れます。

```csharp
_watch = Config.Bind("Reload", "WatchFiles", false,
    new ConfigDescription("PNG がディスク上で変わったら読み直します。", null,
        new SettingMeta { DisplayName = "Watch texture files", Advanced = true, Order = 20 },
        new SectionMeta { DisplayName = "Reloading", Description = "開発者ツールがオンの間だけ。", Order = 10 }));

_size = Config.Bind("Fonts", "AtlasPointSize", 72,
    new ConfigDescription("代替フォントの文字の鮮明さ。", new AcceptableValueRange<int>(24, 160),
        new SettingMeta { Advanced = true, RequiresRestart = true }));
```

### SettingMeta

| プロパティ | ページの動き |
|---|---|
| `string DisplayName` | 設定キーの代わりに表示 |
| `int Order` | セクション内の位置。小さい順で、同じならキー名の順 |
| `bool Advanced` | ページ最上段の **Show advanced settings** をオンにするまで隠す（この行は、Mod に上級者向けの項目があるときだけ出ます） |
| `bool RequiresRestart` | 説明の下に「Takes effect after the game restarts.」を添える |

### SectionMeta

そのセクションのどれか 1 つの項目のタグに入れます。セクションはその項目自身のものです。

| プロパティ | ページの動き |
|---|---|
| `string DisplayName` | セクション名の代わりに表示 |
| `string Description` | セクションの見出しの下に表示 |
| `int Order` | セクション同士の位置。小さい順で、同じなら名前の順 |

## フレームワークを参照しない場合

ページはタグをメンバー名で読むので、同じメンバーを持つオブジェクトなら何でも通ります。ConfigurationManager の属性もそうで、`IsAdvanced`、`DispName`、`Order` は `Advanced`、`DisplayName`、`Order` と同じように読まれます。すでに ConfigurationManager の属性を付けている Mod は、そのままで構いません。

## 設定ページで編集できるもの

- これまで通り、真偽値、数値（`AcceptableValueRange` 付き）、列挙型、`AcceptableValueList` の選択肢。
- 中核 1.2.0 から **文字列の値**。文字列、キーボードショートカット、色など、BepInEx が設定ファイルに文字で書くものすべてです。Enter か、入力欄を離れると反映されます。設定のパーサーが受け付けない値は元に戻り、ページに理由が出ます。
- `KeyboardShortcut` には **Capture key** も付きます。次に押したキーが、押していた修飾キーごと値になります。

意図的に用意していないもの：スライダーと、ページ全体の「すべて初期値に戻す」。項目ごとに **Reset to default** があります。
