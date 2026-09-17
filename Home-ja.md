<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames.png"><img src="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames-panel.png" alt="Drag'n Wash ModFramework" width="420"></picture></p>

[English](Home) | 日本語

**Drag'n Wash ModFramework** は、[Drag'n Wash](https://store.steampowered.com/app/4739660/) 用の前提 Mod（BepInEx 5）です。ゲームに入り込む仕組みを 1 か所にまとめ、ほかの Mod に安定した API を提供することで、いくつもの Mod がぶつからずに一緒に動けるようにします。第一の原則は **すべての Mod が一緒に安全に動くこと** です。

## どこから読むか

| やりたいこと | 読むページ |
|---|---|
| Mod を入れる、Mods 画面を使う、困ったとき | [プレイヤー向け](For-players-ja) |
| フレームワークの上で最初の Mod を作る | [はじめての Mod](Getting-started-ja) |
| API の使い方を調べる | [中核 API](Core-API-ja)、[Text](Text-ja)、[Dialogue](Dialogue-ja)、[Tool window](Tool-window-ja)、[Console](Console-ja)、[Assets](Assets-ja)、[Inspector](Inspector-ja)、[Flags and saves](Flags-and-saves-ja)、[GameEvents](Game-events-ja)、[SettingMeta](Settings-meta-ja) |
| ほかの Mod と一緒に動くか確かめる | [ほかの Mod と一緒に動かす](Playing-well-with-others-ja) |
| よくある質問 | [FAQ](FAQ-ja) |

## 中身

| プラグイン | GUID | Mod が使えるもの |
|---|---|---|
| **中核** | `com.tomxv.dragnwash.modframework` | Mods 画面、ゲームの Options 画面への行の追加、サービス、動作チェック、ゲームの情報 |
| **Text** | `…modframework.text` | ゲームが表示する前のテキストを見て置き換える |
| **Dialogue** | `…modframework.dialogue` | これから表示される台詞や選択肢を、台詞 ID・話者・ノードつきで受け取る |
| **Tool window** | `…modframework.toolwindow` | Mod ごとにタブを足せる共通の F1 ウィンドウ |
| **Assets** | `…modframework.assets` | どの言語でも表示できるフォント、テクスチャとアセットバンドルを Direct3D 12 でも安全に読み込む |
| **Flags and saves** | `…modframework.saves` | セーブスロット、フラグ、すべてのセーブの履歴 |
| **Inspector**（実験的） | `…modframework.inspector` | シーンのオブジェクトと値をゲーム内で編集。ギズモとフリーカメラ |

最新のリリースは中核 **1.1.2**、ライブラリ **1.0.0** です。`main` にはまだリリースしていない中核 **1.2.0**（開発者ツールのスイッチ、設定ページの文字列とキー割り当ての入力欄、[GameEvents](Game-events-ja)、[SettingMeta](Settings-meta-ja)）と、Tool window、Assets、Dialogue の **1.1.0**（[Console](Console-ja)、テクスチャの差し替えとリロード、安定した行キー）、新しい [Inspector](Inspector-ja) ライブラリ（1.0.0）が入っています。リリースまでは実験的な扱いで、Inspector はその後も実験的なままです。1.0.0 以降、公開 API の互換性を壊す変更はメジャーバージョンを上げるときだけにします。

## リンク

- ソースコード、リリース、Issue：[TomXV/dragnwash-modframework](https://github.com/TomXV/dragnwash-modframework)
- Steam ガイド：[日本語](https://steamcommunity.com/sharedfiles/filedetails/?id=3801748578) · [English](https://steamcommunity.com/sharedfiles/filedetails/?id=3801750669)
- リポジトリ内の資料：[GUIDE.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.ja.md)（Mod 作者向けのルール）、[DESIGN.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/DESIGN.ja.md)、[GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md)、[CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md)
- これを使っている Mod：[Drag'n Wash Localization](https://github.com/TomXV/dragnwash-localization)

正本はリポジトリの `docs/` です。この Wiki と食い違うときはリポジトリを信じて、Issue で知らせてください。英語版と日本語版で食い違うときは英語版が新しい内容です。

*非公式のファン制作物で、Gator Dragon Games とは関係ありません。ゲームのファイルは含みません。*

*ロゴは [NotaGames](https://github.com/NotaGames) さんが、ゲームのロゴをもとに描いたものです（許可を得て使用）。*
