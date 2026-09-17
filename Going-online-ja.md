[English](Going-online) | 日本語

> **実験的な機能です。** 中核 1.2.0。`main` にあり、まだリリースには含まれていません。

Mod はゲームと同じ権限で動くので、インターネットと通信する Mod は、マルウェアが紛れ込む場所にもなります。人をだますように作られた Mod をフレームワークが止めることはできません。できるのは、外と通信することをすべての Mod が公に申告する決まりにし、申告していない Mod を目立たせることです。

## Mod 作者の方へ：申告する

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

- 接続するホストは**すべて**並べます。`*.example.com` は `example.com` とその下すべてに一致します。アドレスへ直接つなぐ Mod は、そのアドレスを申告します。
- プレイヤーについての情報（名前、セーブ、入力した文字、その人を追える ID）は、**本人がオンにしてから**送ります。プレイヤーについて何も送らない確認は、既定でオンでも構いません。
- `UpdateRepository` は、何も足す必要はありません。その問い合わせはフレームワークが行い、申告もフレームワークがします。

## プレイヤーの方へ：どう見えるか

- Mods の一覧で、その Mod に **Online（オンライン）** の印。詳細には **Uses the internet:**（インターネットを使用）と接続先。
- その Mod の **Internet** ページ：接続先ごとに、目的・送る内容・止め方。続けて、このセッションで見られた通信。
- **警告色**のとき：申告していない接続先へ、その Mod が接続しました（*Went online without saying so*）。
- [Console](Console-ja) の `mods network` でも同じ内容を出せます。

## 見張り

`NetworkWatch`（**Mods → Drag'n Wash ModFramework → 設定 → 接続を見張る**、既定でオン）は、`UnityWebRequest`、`WebRequest` / `WebClient`、`HttpClient`、ソケット、`TcpClient` を通して、どの Mod がどこへ接続したかを記録します。記録は呼び出し元のスタックで最初に見つかった Mod に付きます。ローカルのファイルと、このパソコン自身（localhost）は数えません。

**見張るだけで、安全を保証する仕組みではありません。** 何も止めず、遅らせません。ネイティブコード、Mod が自前で持つ通信ライブラリ、呼び出し元を隠すコードはすり抜けます。正直な使い方を見えるようにし、うっかりを目立たせるためのもので、Mod が安全だと証明することはできません。

| API | メンバー |
|---|---|
| `NetworkUse` | `Host`、`Purpose`、`Sends`、`TurnOff` |
| `ModInfo.Network` | `NetworkUse[]` |
| `NetworkWatch.Enabled` | プレイヤーの設定 |
| `NetworkWatch.DeclaredBy(guid)` | Mod の申告と、その Mod のためのフレームワークの更新確認 |
| `NetworkWatch.SeenBy(guid)` / `All()` | このセッションの `Connection`：`Guid`、`Host`、`Via`、`Count`、`Declared`、`FirstSeenUtc` |
| `NetworkWatch.HasUndeclared(guid)` | 申告していないホストへ接続していれば true |

正式な説明：[docs/NETWORK.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/NETWORK.ja.md)・GUIDE のルール 11。
