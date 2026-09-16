[English](Game-events) | 日本語

> **実験的な機能です。** 中核 1.2.0 から `main` に入っていますが、まだリリースには含まれていません。

中核（`DragNWash.ModFramework`）の `GameEvents` は、ゲームの出来事をフレームワークが 1 回だけ受け取り、Mod ごとに切り離して渡します。例外を投げた処理はログに残り、Mods 画面でその Mod の下に表示され、ほかの Mod の処理はそのまま動きます。

## 直接つながない理由

`SceneManager.sceneLoaded` に直接つないだ処理が例外を投げると、あとから登録したすべての Mod の処理が止まり、どの Mod のせいかも分かりません。フレームワークの第一原則が防ぎたいのはまさにこれなので、[GUIDE のルール 9](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.ja.md) では、これらの出来事は `GameEvents` から受け取るようお願いしています。

## 使い方

```csharp
private void Awake()
{
    GameEvents.OnSceneLoaded(MyMod.Guid, (scene, mode) => ApplyTo(scene));
    GameEvents.OnGameStarted(MyMod.Guid, () => Log("タイトル画面が出ました。"));
    GameEvents.OnQuitting(MyMod.Guid, SaveMyState);
}

private void OnDestroy() => GameEvents.Remove(MyMod.Guid);
```

| メンバー | 内容 |
|---|---|
| `void OnSceneLoaded(string ownerGuid, Action<Scene, LoadSceneMode> handler)` | シーンが読み込まれるたびに |
| `void OnSceneUnloaded(string ownerGuid, Action<Scene> handler)` | シーンが解放されるたびに |
| `void OnGameStarted(string ownerGuid, Action handler)` | タイトル画面が最初に出て、ゲームの仕組みがそろった時点で 1 回。その後に登録した処理はすぐ呼ばれる |
| `void OnQuitting(string ownerGuid, Action handler)` | ゲームの終了時 |
| `bool IsGameStarted` | タイトル画面が一度出ていれば true |
| `void Remove(string ownerGuid)` | その Mod が登録した処理をすべて外す |

## 処理が失敗したとき

- 例外は Mod の GUID と出来事の名前つきでログに出て、Mods 画面ではその Mod の下に表示されます（ゲームのメンバーが見つからないときの `GameHooks.Unavailable` と同じ表示です）。
- 同じ出来事に対するほかの Mod の処理は、そのまま動きます。
- **3 回続けて**失敗した処理は、そのセッションの間オフになります。1 回成功すれば数え直しです。
- 100 ms より遅い処理はデバッグログに記録されるので、シーンの読み込みが遅いときにどの Mod かをたどれます。

## 毎フレームの出来事はありません

意図的です。それには `MonoBehaviour` の `Update` が向いています。フレームワーク全体の Update を用意すると、すべての Mod のフレーム処理が一か所に集まり、遅い Mod が 1 つあれば全員が巻き添えになります。
