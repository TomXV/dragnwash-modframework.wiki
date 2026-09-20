[English](Console) | 日本語

> **実験的な機能です。** Tool window ライブラリ 1.1.0 から入り、フレームワーク 1.2.0（2026-09-17）でリリースしました。

[Tool window](Tool-window-ja)（F1。Options → Mods → Drag'n Wash ModFramework の **Developer tools** をオンにしたときだけ開きます）の **Console** タブは、ログを流れてくるままに色分けして表示し、コマンドを受け付けます。Mod を作る人やデバッグする人のためのもので、遊ぶだけなら使いません。

## ログ

BepInEx が記録するすべての行が、どの Mod からでも Unity からでも、レベルと出どころ（`DragNWash.ModFramework.Assets` や `Unity Log` のようなログソース名）付きで届きます。最新 2,000 行を保持します。`BepInEx/LogOutput.log` には引き続きすべてが書かれ、Console は見せるものを選ぶだけです。

| レベル | 色 | 主な用途 |
|---|---|---|
| Fatal、Error | 赤 | クラッシュ、例外 |
| Warning | 琥珀 | 差し替えの衝突、読めないファイル、Direct3D 12 の注意 |
| Message | アクセント色 | 人に向けた結果（「3 か所に当てました」など） |
| Info | 通常 | ふつうの進行 |
| Debug | 薄い色 | 細かい追跡。初期設定では非表示 |

タブを開いていないときに Error が来ると、タブのボタンが開くまで **Console !** になります。

Direct3D 12 では、Tool window 1.1.1 と中核 1.3.0 の組み合わせから、中核がフォントアトラスの転送をまとめている間、Console は翻訳された文字を `?` にせずに表示します（[クラッシュレポート](Crash-reports-ja) を参照）。

## 見るものを選ぶ

3 通りの方法があり、どれも同じ設定に書き込みます。設定は Tool window の設定ファイルに保存されるので、再起動しても残ります。

- **タブのボタン**：レベルごとに表示・非表示、出どころで絞り込む入力欄。
- **コマンド**：`log show debug`、`log show info off`、`log level unity info`、`log level DragNWash.ModFramework.Assets debug`、`log level default warning`、`log filter Assets`。
- **Mods 画面**：Options → Mods → Drag'n Wash ModFramework: Tool window → **Console** のセクション：`[Console] Show`（表示するレベル）と `[Console] Levels`（出どころごとの一番低いレベル）。

初期設定：Mod は Info 以上、Unity のログは Warning 以上、Debug は非表示。Error を非表示にもできますが、そのときはタブにそう表示されるので、うっかり見落とすことはありません。

## コマンド

一番下の行に打って Enter。打っている間、次に来られる語が行の上に並びます。最初の語ならコマンド名、そのあとはコマンドが用意した候補（`log` ならレベルや出どころ、`assets` なら `textures` や `reload` など）です。**Tab** で選ばれている候補を入力し、↑↓で候補を移動、Esc で閉じます。候補がないときは↑↓で履歴をたどれます。

| コマンド | 内容 |
|---|---|
| `help`、`help <名前>` | 一覧、または 1 つの説明 |
| `log <n>` | 最後の n 行 |
| `log show <level> [off]`、`log level <source|unity|default> <level>`、`log filter <text>`、`log clear` | 上を参照 |
| `mods` | 読み込まれたプラグインと、フレームワークが使えないと判断した機能 |
| `mods network` | 各 Mod が申告している接続先と、このセッションで実際に見られた接続（[外と通信する Mod](Going-online-ja)） |
| `mods reload <guid>`、`mods watch on|off` | リロードを許している Mod を、ゲームを動かしたまま読み直す。DLL が変わったときの自動リロードをオン・オフする（中核 1.2.0。Developer tools がオンのとき。[Mod のリロード](Mod-reload-ja) を参照） |
| `scene` | 読み込まれているシーン |
| `clear`、`cls` | Console を消す（`log clear` と同じ） |
| `assets textures [filter]`、`assets replacements`、`assets apply`、`assets reload` | [Assets](Assets-ja) ライブラリのもの |
| `inspect ...` | オブジェクトを選ぶ、値を設定する。[Inspector](Inspector-ja) ライブラリのもの |
| `op ...` | Mod が登録した操作。下を参照（実験的な機能です） |

コマンドが例外を投げると、持ち主の Mod 名とともに赤で表示され、それ以外は何も起きません。スクリプト言語はなく、予定もありません。コマンドは Mod が登録するものだけです。

## 操作：`op`

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

`op` は [操作の登録簿](Operations-ja) を使うコマンドです。登録簿には、各ライブラリができることが名前（`library.noun.verb`）付きで並んでいます。

| コマンド | 内容 |
|---|---|
| `op` | すべての操作を説明付きで一覧にする。何かを変える操作には `[write]` と付く |
| `op help <名前>` | 1 つを説明する：読むだけか書き込むか、どの Mod のものか、各パラメーター（型、必須かどうか、受け付ける選択肢）、何を返すか |
| `op <名前> key=value ...` | 実行し、結果を JSON で表示する。リストは 1 行に 1 件で、最後に件数が出る |

補完は、最初に操作の名前を、そのあとは選んだ操作のパラメーターを `name=` の形で出します。`key=value` の形になっていない引数は、操作の説明とともに断られます。

Tool window 自身も操作を 1 つ登録しています。`log.read`：Console の最後の行を、新しいものを最後にして返します。パラメーターは `max`（1〜500。省略すると 50）、`source`（出どころにこの文字を含む行だけ）、`level`（このレベルと、それより重いものだけ）。例：`op log.read max=20 level=Warning`。

## コマンドを足す

```csharp
ToolWindow.AddCommand(MyMod.Guid, "tl", "tl reload | tl find <text>", args =>
{
    if (args.Length > 0 && args[0] == "reload") { Reload(); return "Reloaded."; }
    return "tl reload | tl find <text>";
});
```

- 5 つ目の引数で補完を用意できます。名前のあとに打たれた語（最後は途中の語か、空白直後なら `""`）を受け取り、そこに来られる語を返します。
- 名前は小文字 1 語。別の Mod が先に同じ名前を登録していたら、あなたのものは `あなたのguid:name`（最後のドット以降の短い形でも可）でだけ動き、`help` には両方が並びます。
- 表示したい文字列を返します。`\n` で改行です。セーブを変えるなど、軽い気持ちで実行してはいけないものは `--yes` 引数を求めてください。
- ほかの場所から表示するには `ConsoleLog.Print(text, LogLevel)`。ふつうの BepInEx のログは、Mod 名付きでそのまま出ます。
- コマンドの文字は ASCII にするか、表示する文字を `ToolWindow.PrepareCharacters` に通してください（窓のフォントは起動時に描画されます）。
