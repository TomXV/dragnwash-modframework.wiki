[English](Overrides) | 日本語

> **実験的な機能です**：フレームワーク 1.4.0 から入りました。実験的というのは、あとのバージョンで変わることも、無くなることもある、という意味です。

**Overrides**（`DragNWash.ModFramework.Overrides`、バージョン 0.1.0）は、**コードのない Mod** を動かすライブラリです。ゲームの中で変える値を並べたフォルダーで、ドラゴンを重くしたり、ライトを暖かくしたり、スポンジをゆっくりにしたりできます。コンパイルするものも、実行するものもありません。ライブラリがファイルを読み、オブジェクトが現れたら値を書き込みます。いちばん簡単な作り方は、[Inspector](Inspector-ja) で値を変えて **Export as overrides** を押すことです。

オブジェクトが現れたときではなく、**何かが起きたとき**に変えたいのなら、[Graphs](Graphs-ja) のほうです。フォルダーは同じで、`overrides/` の隣に `graphs/` を置きます。変えられるものも同じ 3 つ（`objects.member.set`、`objects.material.set`、`objects.active.set`）で、変えるときをグラフが選びます。

設計と調査：[プルリクエスト #48](https://github.com/TomXV/dragnwash-modframework/pull/48)

## 遊ぶ人向け

### データの Mod を入れる

overrides の Mod はフォルダーです。ゲームの `BepInEx/plugins` フォルダーに入れて、次の形にします。

```
BepInEx/plugins/Heavier Dragon/
  mod.json
  overrides/main.json
```

フレームワークと Overrides ライブラリが必要です。Developer tools は要りません。値は誰にでも当たります。ゲームを起動すると、その Mod が **Mods** 画面（Options → Mods）に、ほかの Mod と同じように名前・作者・説明つきで並びます。ゲームのスクリプトの private な値を変える Mod なら、説明にそう書かれます。（一覧に出すには、同じリリースの中核が必要です。古い中核でも値は当たりますが、Mods 画面には出ません。）

### オフにする

- **1 つの Mod**：Mods 画面でオフにします。ほかの Mod と同じく、次にゲームを起動したときから効きます（`mod.json` の名前が `mod.json.disabled` に変わり、ライブラリはそれを読まなくなります）。戻すときは、そこでオンにします。
- **overrides の Mod をすべて**：Mods → Drag'n Wash ModFramework: Overrides → Settings → `[General] Enabled`（初期設定はオン）。
- **消す**：その Mod のフォルダーを削除します。

Mod がオフのときは、ゲームの元の値に戻ります。

## Mod を作る人向け

### フォルダー

```
BepInEx/plugins/<Mod>/
  mod.json              名前、作者、説明、バージョン
  overrides/*.json      変える値
```

ライブラリは、`BepInEx/plugins` の中で `mod.json` と `overrides` フォルダーの両方があるフォルダーを探し、`overrides/` の中の `*.json` をすべて、名前の順に読みます。

### mod.json

```json
{
  "name": "Heavier Dragon",
  "authors": ["Tom"],
  "description": "A heavier dragon.",
  "version": "1.0.0"
}
```

| 項目 | 意味 |
|---|---|
| `name` | Mods 画面に出る名前。ないときはフォルダー名 |
| `authors` | 名前のリスト（1 人なら `"author"` でも可） |
| `description` | Mod の詳細に出る説明 |
| `version` | ないときは `1.0.0` |
| `website` | 任意のリンク |
| `guid` | 任意。ないときは `overrides.<フォルダー名>` |

### overrides/*.json

```json
{
  "format": 1,
  "overrides": [
    { "scene": "Wash", "path": "Dragon/Body", "component": "Rigidbody", "member": "mass", "value": "2.5" },
    { "scene": "Wash", "path": "Lights/Key", "component": "Light", "member": "color", "value": "#FFD9A8FF" },
    { "scene": "Wash", "path": "Dragon/Body", "material": "DragonSkin", "property": "_Smoothness", "value": "0.8" }
  ]
}
```

（上のシーン名とオブジェクト名は例です。）

1 行ごとに、どこの・何を・どの値に、を書きます。

| 項目 | 意味 |
|---|---|
| `scene` | オブジェクトがあるシーン。ないときはどのシーンでも |
| `path` | 一番上のオブジェクトからのパス。Inspector の表示と同じ書き方（`Root/Child/Child`） |
| `component` | コンポーネントの型名（`Light`、`Rigidbody`、ゲームのスクリプト） |
| `index` | 同じ型のコンポーネントが複数あるときに、どれか（0 が最初で、初期値） |
| `member` | コンポーネントのフィールドかプロパティ |
| `private` | private なフィールドやプロパティを変えるときは `true` |
| `material` | マテリアルのプロパティのとき：マテリアルの名前（` (Instance)` を除く） |
| `property` | マテリアルのプロパティのとき：シェーダーのプロパティ（`_Smoothness`、`_Color`） |
| `value` | 値。いつもテキストで書きます |

1 行には `path` と `value`、そして `component` と `member`、または `material` と `property` が必要です。マテリアルのときの `component` は任意で、そのマテリアルを表示している Renderer を指します。ないときは、そのオブジェクトの Renderer を使います。マテリアルで変えられるのは色、ベクトル、数値、整数です。テクスチャは変えられません（絵の差し替えは [Assets](Assets-ja) ライブラリの仕事です）。

ライブラリが読めるより新しい `format` のファイルや、2 MB を超えるファイルは読まず、理由をログに書きます。

### 値の書き方

| 型 | 書き方 |
|---|---|
| 数値 | `2.5`（小数点はドット） |
| `bool` | `true` / `false`（`on`/`off`、`yes`/`no`、`1`/`0` も可） |
| `string` | その文字列 |
| enum | 値の名前 |
| `Vector2`、`Vector3`、`Vector4`、`Vector2Int`、`Vector3Int` | カンマで区切った数値：`1, 0.5, 2` |
| `Quaternion` | `x, y, z, w`、またはオイラー角 3 つ |
| `Color` | `#RRGGBB` か `#RRGGBBAA`、または 0〜1 の数値 3 つか 4 つ |
| `Color32` | `#RRGGBB` か `#RRGGBBAA`、または 0〜255 の数値 3 つか 4 つ |
| `Rect` | `x, y, 幅, 高さ` |
| `Bounds` | 中心の x, y, z、続けて大きさの x, y, z |

できないこと：ほかのオブジェクトへの参照（テクスチャ、メッシュ、ほかのオブジェクト）、リストの要素、メッシュの頂点、コンポーネントの追加や削除。override が変えるのは値だけです。何も消さず、メソッドを呼ばず、コードを読み込みません。

### private なフィールド

ゲームのスクリプトは、設定（速さ、強さ、しきい値）のほとんどを private なフィールドに持っています。Inspector では **Show private** で見えます。これを変えるときは、行に `"private": true` を足します。Mods 画面には、その Mod がゲームのスクリプトの private な値を変えると出ます。

### いつ値が当たり、いつ戻るか

- シーンが読み込まれた 1 フレーム後と、その 1 秒後。シーンのスクリプトが最初の数フレームで作るもののためです。
- さらに 0.5 秒ごとに新しい一番上のオブジェクトを探し、パスがそれで始まる行を当てます。各レベルのドラゴンは、そのレベルが始まるとき、つまりシーンの読み込みよりずっとあとに作られます。`DragonRyanA (Clone)/...` の行は、そのドラゴンが来るたびに当たります。
- 1 つのオブジェクトには 1 回だけ書き込みます。そのオブジェクトの新しいコピーには、また書き込みます。
- 最初に書き込む前に、ゲームの値を覚えておきます。`overrides reload` は、ファイルを読み直す前にすべての値を元に戻します。オフにした Mod は、次の起動から当たりません。
- 対象のオブジェクトがなくてもエラーではありません。シーンの中で何も見つからなかった行は、ログに名前が出ます。ゲームのアップデートでオブジェクトの名前が変わっても、失うのはその 1 行だけで、ゲームは止まりません。書き込めない行（そのメンバーがない、値の型が違う）は、ログに Warning で出ます。
- ゲームのスクリプトが、同じ値をまた設定することがあります（たとえばドラゴンの音量や、Animator が毎フレーム動かす骨）。Overrides はそれと争いません。そういう値は override に向きません。

### 2 つの Mod が同じ値を変えるとき

読み込み順であとの Mod が勝ちます。読み込み順はフォルダー名の順です。ログには両方の名前が出るので、自分の編集が効かない理由が分からない、ということがありません。

### Console

[Tool window](Tool-window-ja) が入っていれば、[Console](Console-ja) で次のコマンドが使えます。

| コマンド | 内容 |
|---|---|
| `overrides` | overrides の Mod ごとに、ここまでに書き込んだ値の数と、ファイルの問題 |
| `overrides reload` | ゲームの値に戻し、ファイルを読み直して当て直す。ゲームを動かしたままファイルを直すときに |

C# からは `GameOverrides.Mods`（同じ報告）、`GameOverrides.Reload()`、`[BepInDependency]` 用の `GameOverrides.Guid`。

### Inspector から書き出す

Overrides ライブラリが入っていれば、[Inspector](Inspector-ja) の **History** の画面に **Export as overrides** が出ます。

1. Inspector で値を変えます（**Developer tools** をオンにして F1）。
2. **History** を開いて **Export as overrides** を押します。
3. **Name**（フォルダー名。空なら「My changes」）、**Author**、**Description** を入れて **Export** を押します。
4. Console で `overrides reload` と打つか、ゲームを再起動すると、Mod として動きます。

書き出すのは `BepInEx/plugins/<Name>/mod.json` と `overrides/main.json` で、場所ごとに 1 行、いまの値で書きます。ゲームの値に戻っている編集は入れません。同じ Mod にもう一度書き出すと、新しいファイル（`inspector-<日付>-<時刻>.json`）を足し、`mod.json` はそのままです。override にできない編集は、理由とともにログに出して外します：リストの要素、メッシュの頂点、Animator のパラメーターとクリップの差し替え、GameObject の行、マテリアルのシェーダーと描画順（render queue）。

人に渡すときは、そのフォルダーを送ります。

### コンテンツポリシー

override のファイルが持つのは、人が手で変えた値と、オブジェクトを見つけるのに必要な名前（パス、コンポーネント名、メンバー名）だけです。これは[コンテンツポリシー](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.ja.md)に合っています。手で作ったもの・変えたものは OK で、ゲームのデータをそのまま写したものは NG です。書き出すのは History が変更として記録したものだけで、オブジェクトの値をまるごと書き出すことはしません。
