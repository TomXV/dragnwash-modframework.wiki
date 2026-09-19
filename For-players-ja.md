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

## 更新のお知らせ

中核 1.1.0 から、入れている Mod に新しいリリースがあると、タイトル画面に **N updates available in Mods** と出て、Mods 画面ではその Mod に **Update**（日本語では「更新あり」）の印と、リリースページを開くボタンが出ます。確認するのは GitHub リポジトリを指定している Mod だけで、それぞれ 1 日に 1 回までです。GitHub の公開 API に最新リリースを問い合わせるだけで、あなたやゲーム、ほかの Mod についての情報は送りません。ほかの Web ページと同じく、GitHub には IP アドレスが伝わります。ダウンロードはしません。止めるには **Mods → Drag'n Wash ModFramework → Settings（設定）→ Check for updates（更新を確認する）** をオフにしてください。

## Mods 画面

ゲームの **Options** 画面から **Mods** を開きます。マウスでもゲームパッドでも操作でき、Steam Deck でも使えます（選択中の項目に細い白い枠が付きます）。

- **左の一覧：** 読み込まれたすべての BepInEx の Mod。フレームワークを使っていない Mod も出ます
  - **Library（ライブラリ）** は、ほかの Mod が土台にする前提 Mod の印です
  - **Conflict（競合）** は、ほかの Mod と同じゲームのメソッドにパッチを当てている Mod の印です。それでも動くことは多いですが、何かおかしいときはまずここを見てください
  - **Online（オンライン）** は、インターネットを使う Mod の印です（中核 1.2.0）。**Internet** ページに、接続先・目的・送る内容・止め方が出ます。警告色のときは、知らせていない所へその Mod が接続したという意味です。[外と通信する Mod](Going-online-ja) を参照
- **右の詳細：** 説明、バージョン、作者、Web サイト、使っているライブラリ、このゲームのビルドでは使えない機能
- **設定：** Mod の BepInEx の設定が、ゲーム内で変えられるページとして出ます
- **オン・オフ：** 次にゲームを起動したときに反映されます。ほかの Mod が必要としている Mod をオフにしようとすると、先に確認します
- **アンインストール**（中核 1.1.0 以降）：2 回押すと、次にゲームを起動したときにその Mod が削除されます。それまでは取り消せます。フレームワーク、ライブラリ、BepInEx はインストーラーで削除します

## 開発者ツールと F1 の窓

Mod を作る人や翻訳する人のための道具（Console などのタブがある F1 のツールの窓、[Inspector](Inspector-ja)、[Bridge](Bridge-ja)）は、**Developer tools**（開発者ツール）がオンのときだけ動きます：Options → Mods → Drag'n Wash ModFramework → Developer tools。オフのときは何も動きません。遊ぶだけなら、オフのままにしてください。Inspector は自分で入れる必要があります。[Inspector](Inspector-ja) を見てください。

## うまく動かないとき

1. ゲームが落ちたときは、そのあとに開く窓（フレームワーク 1.3.0 から）か、`BepInEx/CrashReports` のレポートを見る：[クラッシュレポート](Crash-reports-ja)
1. Mods 画面で Mod を 1 つずつオフにして再起動し、どれが原因か確かめる
2. ゲームのフォルダの `BepInEx/LogOutput.log` を見る。`Error` や `Exception` の行と、「Game methods patched by more than one mod」の一覧が手がかりになります
3. Windows on ARM では、ゲームの Steam の起動オプションに `-force-d3d11` を入れる（Mod ではなくゲーム側の問題です）
4. ログと Mods 画面の Mod の一覧を添えて [Issue](https://github.com/TomXV/dragnwash-modframework/issues) で知らせる

## アンインストール

- **1 つの Mod：** **Options → Mods →** その Mod **→ アンインストール**、またはその Mod のインストーラーから。Mod が指定しているプレイヤーのデータ（作業ファイルなど）は、インストーラーで削除を選ばない限り残ります
- **すべて：** フレームワークを使う Mod のインストーラーで **アンインストール** を選んでください。1.1.0 以降の Mod は同じ共通インストーラーを同梱していて、ほかの Mod が必要としている間はフレームワークを残し、BepInEx は選んだときに、ほかに使うものがなければ削除します。`BepInEx/SaveHistory` のセーブ履歴は、削除を選ばない限り残ります
