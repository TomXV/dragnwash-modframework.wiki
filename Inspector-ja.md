[English](Inspector) | 日本語

> **実験的な機能で、今後もそのままです。** ライブラリ **Inspector**、`DragNWash.ModFramework.Inspector.dll`、名前空間 `DragNWash.ModFramework.Inspector`。フレームワーク 1.2.0 でリリースしました。変わったりなくなったりすることがあり、これで加えた編集は動いているセッションを壊すことがあります。フレームワークのリリースには同梱し、Mod のリリースは [Tool window](Tool-window-ja) だけを同梱して外せます（Drag'n Wash Localization は外しています）。

## 導入

手動での導入が必要です。Inspector は、Mod に同梱されるインストーラーには入っておらず、Drag'n Wash Localization にも入っていません。使うときは、[フレームワークのリリース](https://github.com/TomXV/dragnwash-modframework/releases)から `DragNWash.ModFramework-<バージョン>.zip` をダウンロードし、中の `BepInEx/plugins/DragNWash.ModFramework.Inspector` フォルダーを、ゲームの `BepInEx/plugins` フォルダーにコピーしてください。そのうえで **Developer tools**（Options → Mods → Drag'n Wash ModFramework）をオンにし、F1 を押します。外すときは、そのフォルダーを削除します。

Tool window（F1。**Developer tools** がオンのとき）の **Inspector** タブ。シーンのオブジェクト、そのコンポーネントとマテリアル、すべてのフィールドとプロパティを、ゲームを動かしたまま読み、書き換えられます。Unity のエディターの Inspector がやることを、ビルドしかないゲームに対して。何も保存しません。編集はシーンの読み直しかゲームの終了までのものです。

```csharp
[BepInDependency(Inspector.Guid, BepInDependency.DependencyFlags.SoftDependency)]
```

## タブ

- **ツールバー**：☰ Tree（ヒエラルキー。必要なときだけ）、◎ Pick、↑ Parent、**Edit ▾**（Move / Rotate / Scale、メッシュ編集、Reset）、**View ▾**（Highlight、Bones、Wireframe、フリーカメラ、デバッグ表示）、◐ History、↺ Refresh、検索欄。メニューはウィンドウの中に収まり、長いときはスクロールします。開いたメニューの下にあるものは、マウスに反応しません。その下に選択のパスのパンくず。親の名前はボタンです。
- **Pick**：ゲーム内のオブジェクトをクリックして選びます。uGUI の要素を先に、次にポインターの周りで画面上の bounds が最も小さい Renderer。コライダーは要りません。ホイールで重なった候補を切り替え、選ばれる候補は枠と名前で示されます。**Highlight** は選択中のものに枠と名前タグを出し続けます。
- **コンポーネント**はメンバーの上に横並びのボタン（Renderer のマテリアルも並びます）。その下に**メンバー**：public を先に、非公開は **Show private** の下に、毎フレーム読み直し（**Freeze** で止まります）。Transform はまず位置・回転・スケール、**All members** で残りも。

## 編集

| 型 | 操作 |
|---|---|
| `bool` | トグル |
| 数値 | 入力欄：打って Enter、または欄を離れる。あるいは欄を押したまま上下にドラッグ |
| `string` | 入力欄 |
| 列挙型 | 値を順に切り替えるボタン |
| `Vector2/3/4`、`Quaternion`（オイラー角）、`Rect`、`Bounds`、`Vector2Int/3Int` | 成分ごとの欄 |
| `Color`、`Color32` | チャンネルごとの欄と、カラーピッカーを開く色見本（彩度×明度の正方形、色相バー、RGBA のバー、16 進） |
| `UnityEngine.Object` の参照 | 名前と **Go**（テクスチャの Go は [Assets](Assets-ja) タブをそのテクスチャで開きます） |
| リストと配列 | **Expand** で要素ごとに 1 行 |

マテリアルのメンバーはシェーダーのプロパティ（Float、上下限付きの Range、Int、Color、Vector、Texture）とキーワードです。setter が投げた例外はその行に出ます。

## Code 表示

コンポーネントごとに **Code** 表示があります。型とアセンブリ、メソッドの一覧、それらに Mod が当てている Harmony パッチ（とその持ち主）、UnityEvent のリスナー、メソッドの IL（Mono.Cecil で読みます。C# にしたいときは、ゲームのファイルを dnSpy や ILSpy で開いてください）。

- **Copy** は `Type:Method` をコピーします。`AccessTools.Method` にも `GameHooks.Require` にもそのまま渡せます（[中核 API](Core-API-ja)）。
- **Patch** は Harmony パッチ一式をコピーします。`GameHooks.Require` の確認、`[HarmonyPatch]` 属性（名前だけでは曖昧なときは引数の型と渡し方も）、`__instance`・ゲーム側の引数名・参照渡しの `ref`・`__result` を持つ Prefix と Postfix。Mod に貼り、GUID と機能名を埋めれば動きます。

## デバッグ表示、ボーン、メッシュ

- **デバッグ表示**（View ▾）：同じ種類のものをまとめて枠で示します。カメラに映るすべての Renderer、選択の子孫、または検索に合うもの。アクティブなオブジェクトのコライダー・トリガー・ライトも出せます（選択中のものだけ、またはシーン全体）。コライダーとライトは形のまま描きます。Box は箱、Sphere は球、Capsule はカプセル、スポットライトは円錐。凸形状の MeshCollider はラベルに convex と出ます。
- **MeshCollider** は、メッシュが読めればワイヤーフレームで描きます。形を物理エンジンだけが持っている場合は、範囲の 6 方向から**レイで写し取ります**。写し取った形は推定で、細い部分やくぼみは写らないことがあり、ラベルにもそう出ます。
- **Bones**（B）はスキンメッシュのボーンを描き、関節をクリックするとそのボーンを選びます。**Wireframe**（N）は選択のメッシュを描きます。
- **メッシュの頂点編集**（M）は **Inspector の中でもさらに実験的な機能**です。メッシュのコピーの頂点をドラッグします（GPU にしかないメッシュは先に読み出します）。History と **Reset mesh** があります。スキンメッシュは編集できず、何も保存されません。

## ギズモとフリーカメラ

- **Move / Rotate / Scale** はゲーム画面にオブジェクトのローカル軸を描きます。軸か先端をドラッグ。位置・回転・スケールの読み出しが出て、ツールバーの **Reset** でギズモが変えた分を戻せます。
- **Camera**（C）：ゲームのカメラのコピーを、Unity のシーンビューと同じく右ボタンを押したまま飛ばします（マウスで視点、W A S D、Q E、Shift で速く、ホイールで速度）。その間ゲームのカメラは無効で、止めると戻ります。

## History と Reset

- すべての編集（行、ギズモ、カラーピッカーは変更 1 回につき 1 件）が **History** に変更前と変更後つきで並びます。項目ごとの **Revert** / **Redo**、**Undo last**、**Clear**。
- 編集した行の **Reset** は、最初の編集の前の値に戻します。行の右クリックで元の値・直前の値・コピー、x / y / z（r / g / b / a）の欄の右クリックでその成分だけ。

## キー

入力欄にカーソルがないとき：**W / E / R** ギズモ、**Q** オフ、**P** ピック、**H** ハイライト、**T** ツリー、**C** カメラ、**B** ボーン、**N** ワイヤーフレーム、**M** メッシュ編集、**Ctrl+Z** 元に戻す、**Ctrl+↑** 親、**Esc** でメニュー・ピック・ギズモを閉じる。

## Console と API

- `inspect` でルート一覧、`inspect <名前かパス> [コンポーネント]` で選択、`inspect set <パス> <コンポーネント> <メンバー> <値>`、`inspect pick`。
- `Inspector.Inspect(UnityEngine.Object target)` で、Mod 自身のタブからオブジェクト・コンポーネント・マテリアルを開けます。[Assets](Assets-ja) タブのテクスチャの **Inspect** ボタンがこれを使っています。
- Inspector が Tool window に求めるものは公開 API です：`ToolWindow.AddOverlay`（窓が開いている間、ゲーム画面に描く）、`BlockGameInput`、`Drawable`。

元の文書：[docs/INSPECTOR.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/INSPECTOR.ja.md)。
