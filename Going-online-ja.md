[English](Going-online) | 日本語

> **実験的な機能です。** 中核 1.2.0 と、`mods network` は Tool window 1.1.0 でリリースしました（フレームワーク 1.2.0、2026-09-17）。

Mod はゲームと同じ権限で動くので、何をどこへでも送れます。プレイヤーにはそれが見えず、ほとんどの人は Mod のソースを読みません。フレームワークの決まりは単純です。**外と通信する Mod はそのことを申告し、プレイヤーは驚く前に Mods 画面でそれを確かめられる。**

## なぜ必要か

外と通信する Mod は、マルウェアが紛れ込む場所にもなります。Mod はプレイヤーのファイルを外へ送ったり、コードを取ってきて実行したりでき、そうしながら普通の Mod のように見せられます。人をだますように作られた Mod を、フレームワークが止めることはできません（[これができないこと](#これができないこと)）。できるのは、外と通信することを、すべての Mod が公に申告すべきことにすることです。そうすれば、

- プレイヤーは、遊ぶ前にも遊んでいる間にも、どの Mod がどこと何のために通信するかを確かめられる
- 申告していない所へ接続した Mod は、Mods 画面とログで目立ち、プレイヤーやレビューする人、ほかの Mod 作者の目に留まる
- 正直な Mod 作者には、自分の Mod が何をするかを伝える、分かりやすい決まった方法がある

3 つの部分からなります。Mod 作者向けの**ルール**（[GUIDE](Playing-well-with-others-ja) のルール 11）、Mods 画面に表示される `ModInfo.Network` での**申告**、そしてどの Mod が実際に通信したかを記録し、申告していない Mod に印を付ける**見張り**です。

## Mod 作者の方へ：ルール

インターネットに接続する Mod は、接続先のホストを**すべて** `ModInfo.Network` に並べ、何のためか・何を送るか・どう止めるかを書きます。プレイヤーについての情報（名前、セーブ、入力した文字、その人を追える ID）は、**本人がオンにしてから**送ります。プレイヤーについて何も送らない確認は、フレームワークの更新確認のように既定でオンでも構いません。

## Mod 作者の方へ：申告

```csharp
ModFramework.Register(new ModInfo
{
    Guid = MyMod.Guid,
    DisplayName = "My Mod",
    Network = new[]
    {
        new NetworkUse
        {
            Host = "api.example.com",          // または "*.example.com"
            Purpose = "Downloads the latest word list once a day.",
            Sends = "The language you chose. Nothing that identifies you.",
            TurnOff = "Mods → My Mod → Settings → Online word list",
        },
    },
});
```

- ホストは完全一致で照合します。`*.example.com` は `example.com` とその下すべてに一致します。アドレスへ直接つなぐ Mod は、そのアドレスを申告します。
- `UpdateRepository` は、何も足す必要はありません。その問い合わせ（`api.github.com` へ）はフレームワークが Mod の代わりに行い、申告もフレームワークがします。フレームワーク自身の更新確認も同じ形で申告しています。プレイヤーが更新確認をオフにすると、これらの項目は消えます。
- `TurnOff` には、プレイヤーが Mods 画面でたどる道筋を書いてください。

## プレイヤーの方へ：どう見えるか

Mods 画面（Options → Mods）では次のように出ます。

- 一覧：ホストを申告しているか、通信が見られた Mod に **Online（オンライン）** のタグ。
- 詳細：**Uses the internet:**（インターネットを使用）と接続先。
- **Internet** ページ（Settings の上のボタン）：接続先ごとに **What for**（何のため）・**What is sent**（何を送るか）・**How to turn it off**（止め方）。続けて、このセッションでその Mod が接続したのが**見られた**先。
- **警告色**のとき：申告していない接続先へ、その Mod が接続しました。詳細には *Went online without saying so:*（申告せずに通信した）と出て、Internet ページではその接続先に *not declared by the mod*（Mod が申告していない）と付きます。ログにも警告が出ます。

[Console](Console-ja) の `mods network` でも、読み込まれている全プラグインについて同じ内容を出せます。

## 見張り

`NetworkWatch`（**Mods → Drag'n Wash ModFramework → Settings → Watch connections**、`[Network] Watch connections`、既定でオン）は、どの Mod がどこへ接続したかを記録します。見張るのは次の呼び出しです。

| API | 見張る所 |
|---|---|
| `UnityWebRequest` | `SendWebRequest()` |
| `WebRequest`（`WebClient` も経由する） | `Create`・`CreateDefault`・`CreateHttp` |
| `HttpClient` | Get / Post / Send がすべて行き着く `SendAsync(request, option, token)`。`System.Net.Http` が読み込まれた時点から |
| `Socket` | `Connect(EndPoint)`・`Connect(host, port)`・`BeginConnect(EndPoint, ...)`・`BeginConnect(host, port, ...)`・`ConnectAsync(SocketAsyncEventArgs)`・`SendTo(..., EndPoint)` |
| `TcpClient` | `Connect(host, port)` |

呼び出しのたびに、呼び出し元のスタックで最初に見つかったプラグインを探し、Mod・ホスト・API を記録します。ある Mod があるホストに初めて接続したとき、申告済みならログに情報を 1 行、未申告ならログに**警告**を出し、上に書いた印を Mods 画面に付けます。

- **数えるのは一番外側の呼び出しだけ。** `CreateHttp` は `Create` を、`Connect("host")` は `Connect(アドレス)` を呼びます。ホスト名の入った 1 件だけを残します。`HttpWebRequest`・`HttpClient`・TLS の中で開かれるソケットは、それを始めた呼び出しの側で数えます。
- **数えないもの：** `file:`・`jar:` などネットワークでない URL、`localhost` とループバックのアドレス。名前解決（`Dns`）は見張りません。名前解決だけでは、リゾルバーに名前が送られるだけだからです。
- **記録はスタック上の最初のプラグインに付きます。** ライブラリが Mod の代わりに通信すれば、ライブラリの分になります。後で別スレッドで動き、スタックに Mod がいないコード（async の続き）は誰にも付けず記録しません。それを始めた呼び出しの方で記録済みです。
- **負荷：** 見張る呼び出しごとにスタックをたどります。通信はまれなので問題になりません。

### これができないこと

**見張るだけ**です。何も止めず、遅らせず、変えません。見張りの中で失敗しても握りつぶし、Mod の通信はそのまま進みます。

**安全を保証する仕組みではありません。** ネイティブコード、Mod が自前で持つソケットのライブラリ、見張りを外す Harmony の小細工、呼び出し元を隠すコードは、すり抜けます。正直な使い方を見えるようにし、うっかりを目立たせるためのもので、Mod が安全だと証明することはできません。Internet ページにもそのことを 1 行で書いています。

## オフにするには

- **ある Mod の通信：** その Mod の Internet ページの **How to turn it off**（止め方）に従うか、Mods 画面でその Mod をオフにします。
- **更新確認**（フレームワークのものと、`UpdateRepository` を設定したすべての Mod のもの）：**Mods → Drag'n Wash ModFramework → Settings → Check for updates**。
- **見張りそのもの：** **Mods → Drag'n Wash ModFramework → Settings → Watch connections**。オフにすると何も記録せず、Internet ページには見張りがオフだと出ます。申告の表示はそのまま残ります。

## API

| API | メンバー |
|---|---|
| `NetworkUse` | `Host`、`Purpose`、`Sends`、`TurnOff` |
| `ModInfo.Network` | `NetworkUse[]` |
| `NetworkWatch.Enabled` | プレイヤーの設定 |
| `NetworkWatch.DeclaredBy(guid)` | Mod の申告と、その Mod のためのフレームワークの更新確認 |
| `NetworkWatch.SeenBy(guid)` / `All()` | このセッションの `Connection`：`Guid`、`Host`、`Via`、`Count`、`Declared`、`FirstSeenUtc` |
| `NetworkWatch.HasUndeclared(guid)` | 申告していないホストへ接続していれば true |
