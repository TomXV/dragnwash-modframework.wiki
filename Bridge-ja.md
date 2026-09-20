[English](Bridge) | 日本語

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

**Bridge**（`DragNWash.ModFramework.Bridge`、バージョン 0.1.0）は、この PC の AI クライアント（Claude Code、VS Code、Cursor など）が、動いているゲームを [Model Context Protocol](https://modelcontextprotocol.io/specification/2025-06-18)（MCP）で**読める**ようにするライブラリです。読めるのは、オブジェクトとその値、ログ、Mod、セーブ、会話です。何かを変えることはできません。Mod を作る人やデバッグする人のためのもので、遊ぶだけなら使いません。

Windows と Steam Deck（ゲームの Linux 版）で確かめました。

設計：[docs/BRIDGE.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/BRIDGE.ja.md)

## オンにしない限り動きません

- Bridge は、中核と [Tool window](Tool-window-ja) とは別のライブラリです（その 2 つが必要です）。Mod のリリースからは外せますし、遊ぶ人が自分で足さない限り入りません。
- **初期設定はオフ**で、**Developer tools**（Options → Mods → Drag'n Wash ModFramework）がオンの間しか動きません。どちらかをオフにすると止まり、すべてのクライアントを切ります。
- 待ち受けるのは**この PC の中だけ**で、**読むだけ**です。

## オンにする

どれも同じ設定を変えます。

- F1 の窓の **Bridge** タブで **Turn on**。
- Mods 画面：Mods → Drag'n Wash ModFramework: Bridge → Settings → **Let AI clients read the game (MCP)**（`[Bridge] Enabled`）。
- [Console](Console-ja) で `bridge on`。

オンにすると、`http://127.0.0.1:47821/mcp` で待ち受けます。ポートは `[Bridge] Port`（詳細設定。1024〜65535）です。ほかのプログラムがすでに 47821 を使っていると Bridge タブにそう出るので、Bridge の設定で別のポートにします。

Bridge が待ち受けている間は、ゲームの窓が前面になくてもゲームは動き続け、クライアントに答えられます。Bridge が止まると、ゲームの元の設定に戻ります。

## クライアントの設定

### Claude Code

```
claude mcp add --transport http dragnwash http://127.0.0.1:47821/mcp --header "Authorization: Bearer <トークン>"
```

Bridge タブの **Copy setup** を押すと、トークンを埋めたこのコマンドがクリップボードに入ります（ポートを変えていれば、そのポートで）。一度実行すれば、クライアントが覚えています。

### VS Code と Cursor

VS Code（`.vscode/mcp.json`）と Cursor（`mcp.json`）は、HTTP のサーバーの項目に、同じ URL と同じ `Authorization` ヘッダーを書きます。トークンは **Copy setup** で取れます。

## クライアントにできること

見ることだけです。[操作の登録簿](Operations-ja)の**読む**操作が 1 つずつツールになります（ドットは `_` になり、`inspector.member.get` は `inspector_member_get` というツールです）。説明と引数もそのまま付きます。中核とすべてのライブラリが入っていれば 22 のツールで、たとえば `game_info`、`scene_list`、`mods_list`、`log_read`、`inspector_objects_find`、`inspector_member_get`、`saves_flags_list`、`dialogue_recent`、`text_shown` です。一覧は[操作の登録簿](Operations-ja)のページにあります。

- 書き換える操作は出しません。
- ゲーム自身のコードを見せる操作（コードグラフ）は、この PC のページ専用で、AI クライアントには出しません。
- クライアントのためにファイルを読み書きすることはありません。返すのは、操作が返すものだけです。
- 呼び出しはゲームの中で 1 つずつ動き、ログには `mcp:<クライアント名>` と残ります。

## 安全策

- **この PC の中だけ。** 127.0.0.1 だけで待ち受けるので、ほかのコンピューターからはつながりません。Windows のファイアウォールの許可を求める画面も出ません。
- **トークン。** すべての要求に `Authorization: Bearer <トークン>` が要ります。トークンは最初の起動で作り、ゲームのフォルダーではなく利用者のプロファイルに置きます。Windows では `%LOCALAPPDATA%/DragNWash ModFramework/bridge-token.txt`、Linux と Steam Deck では `~/.local/share/DragNWash ModFramework/` です。
- **ウェブページからは呼べません。** `Host` が `127.0.0.1:<ポート>` か `localhost:<ポート>` でない要求（自分の名前をこの PC に向けるウェブサイト）は断ります。ブラウザーが付ける `Origin` のある要求も断ります。
- **上限。** 同時に接続は 8 本、クライアントは 4 つまで。30 分使われないクライアントは終わります。1 つのクライアントから 1 秒に 20 回まで。要求は 1 MB まで、結果は 20 万文字まで。ゲームの中で 10 秒を超える呼び出しは、時間切れのエラーを返します。
- **New token**（Bridge タブ、または `bridge token new`）でトークンを作り直し、すべてのクライアントを切ります。**Copy setup** で設定し直してください。トークンが漏れたかもしれないときに使います。
- **Disconnect all**（Bridge タブ、または `bridge disconnect`）で、すべてのクライアントの接続を切ります。

## 見えるもの

- **Bridge タブ**（F1）：オフか、どのポートで待ち受けているか。つながっているクライアント（クライアントが名乗った名前）。最近の呼び出し。**Turn on** / **Turn off**、**Copy setup**、**New token**、**Disconnect all**。
- **Mods 画面**：ネットワークを使うほかの Mod と同じく、Bridge には **Online** の印が付きます。**Internet** ページには、127.0.0.1（この PC の中だけ、受ける側）で待ち受けること、動いているゲームについての AI クライアントの問い合わせに答えること、PC の外には何も出ないことが書かれています。[外と通信する Mod](Going-online-ja) を参照。

## Console

| コマンド | 内容 |
|---|---|
| `bridge` | オフか待ち受け中か、つながっているクライアント |
| `bridge on`、`bridge off` | オン・オフ（`[Bridge] Enabled`） |
| `bridge token new` | トークンを作り直す。すべてのクライアントを切ります |
| `bridge disconnect` | すべてのクライアントを切る |

## ページ

Bridge は、この PC の中で**ページ**も出します。Inspector の **Graph** ボタンで開きます。表示は 2 つあり、**コードグラフ**はゲームのコードをノードで描き、**Graphs** は何かを「する」コードのない Mod のエディターです（[Graphs](Graphs-ja)）。MCP とは別のサインインで、AI クライアントからは見えません。開く場所は `[Bridge] OpenPageIn` で選びます：`App`（Windows で専用の窓、CodeGraph.exe）か `Browser`。**New token**、**Disconnect all**、Bridge のオフで、ページもサインアウトします。[コードグラフ](Code-graph-ja)と [Graphs](Graphs-ja) を参照。

## まだないもの

クライアントからの書き換え、ほかのコンピューターからの接続、ローカルのプログラムを起動する形しか使えないクライアント（Claude Desktop）向けの仲立ちはありません。仲立ちは、必要な人が出てきたら作ります。（ページ自身はグラフの保存・開始・停止ができます。この 3 つはページにだけ開かれていて、AI クライアントからは見えません。）Proton は試していません（Steam Deck ではゲームの Linux 版が動きます）。
