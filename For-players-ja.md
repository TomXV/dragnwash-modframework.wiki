[English](For-players) | 日本語

## 自分で入れる必要はありますか？

ふつうはありません。フレームワークを使う Mod のインストーラーが一緒に入れます（Drag'n Wash Localization の `Install.exe` や `install-steamdeck.sh` など）。

手動で入れる場合：

1. ゲームに [BepInEx 5.4.23.5](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5) を入れる
2. [Releases](https://github.com/TomXV/dragnwash-modframework/releases/latest) から `DragNWash.ModFramework-<バージョン>.zip` をダウンロードし、ゲームのフォルダ（`BepInEx` と同じ場所）に展開する
3. ゲームを起動する

zip を展開すると、プラグインが `BepInEx/plugins/DragNWash.ModFramework*/` に、プリローダーが `BepInEx/patchers/DragNWash.ModFramework.Preloader.dll` に入ります。

## 入っているか確かめる

タイトル画面の右下、ゲームのビルド番号のすぐ上に **Drag'n Wash ModFramework &lt;バージョン&gt;** と、読み込んだ Mod の数が出ます。

## Mods 画面

ゲームの **Options** 画面から **Mods** を開きます。マウスでもゲームパッドでも操作でき、Steam Deck でも使えます（選択中の項目に細い白い枠が付きます）。

- **左の一覧：** 読み込まれたすべての BepInEx の Mod。フレームワークを使っていない Mod も出ます
  - **Library（ライブラリ）** は、ほかの Mod が土台にする前提 Mod の印です
  - **Conflict（競合）** は、ほかの Mod と同じゲームのメソッドにパッチを当てている Mod の印です。それでも動くことは多いですが、何かおかしいときはまずここを見てください
- **右の詳細：** 説明、バージョン、作者、Web サイト、使っているライブラリ、このゲームのビルドでは使えない機能
- **設定：** Mod の BepInEx の設定が、ゲーム内で変えられるページとして出ます
- **オン・オフ：** 次にゲームを起動したときに反映されます。ほかの Mod が必要としている Mod をオフにしようとすると、先に確認します

## うまく動かないとき

1. Mods 画面で Mod を 1 つずつオフにして再起動し、どれが原因か確かめる
2. ゲームのフォルダの `BepInEx/LogOutput.log` を見る。`Error` や `Exception` の行と、「Game methods patched by more than one mod」の一覧が手がかりになります
3. Windows on ARM では、ゲームの Steam の起動オプションに `-force-d3d11` を入れる（Mod ではなくゲーム側の問題です）
4. ログと Mods 画面の Mod の一覧を添えて [Issue](https://github.com/TomXV/dragnwash-modframework/issues) で知らせる

## アンインストール

フレームワークを入れた Mod のインストーラーから行ってください。ほかの Mod が必要としている間はフレームワークを残す必要があり、インストーラーがそのように処理します。`BepInEx/SaveHistory` のセーブ履歴は、自分で消さない限り残ります。
