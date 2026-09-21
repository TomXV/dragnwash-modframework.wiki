<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames.png"><img src="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames-panel.png" alt="Drag'n Wash ModFramework" width="420"></picture></p>

[English](Home) | 日本語

**Drag'n Wash ModFramework** は、[Drag'n Wash](https://store.steampowered.com/app/4739660/) 用の前提 Mod（BepInEx 5）です。ゲームに入り込む仕組みを 1 か所にまとめ、ほかの Mod に安定した API を提供することで、いくつもの Mod がぶつからずに一緒に動けるようにします。第一の原則は **すべての Mod が一緒に安全に動くこと** です。

## どこから読むか

| やりたいこと | 読むページ |
|---|---|
| Mod を入れる、Mods 画面を使う、困ったとき | [プレイヤー向け](For-players-ja) |
| Inspector と F1 のツールウィンドウを使えるようにする | [Inspector](Inspector-ja)（入れ方） |
| ゲームが落ちた理由を調べる | [クラッシュレポート](Crash-reports-ja) |
| フレームワークの上で最初の Mod を作る | [はじめての Mod](Getting-started-ja) |
| すべての Mod が一緒に安全に動くためのきまりを知る | [ほかの Mod と一緒に動かす](Playing-well-with-others-ja)（Mod 作者のガイド） |
| API の使い方を調べる | [中核 API](Core-API-ja)、[Text](Text-ja)、[Dialogue](Dialogue-ja)、[Tool window](Tool-window-ja)、[Console](Console-ja)、[Assets](Assets-ja)、[Inspector](Inspector-ja)、[Flags and saves](Flags-and-saves-ja)、[GameEvents](Game-events-ja)、[SettingMeta](Settings-meta-ja)、[操作の登録簿](Operations-ja) |
| Mod をインストーラーつきで配る、ゲームを動かしたまま Mod を読み直す | [インストーラー](Installer-ja)、[Mod の再読み込み](Mod-reload-ja) |
| コードのない Mod を作る | [Overrides](Overrides-ja)（値）、[Graphs](Graphs-ja)（これが起きたら、これをする） |
| AI クライアントにゲームを読ませる、ゲームのコードをグラフで見る | [Bridge](Bridge-ja)、[コードのグラフ](Code-graph-ja) |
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
| **Overrides**（実験的） | `…modframework.overrides` | コードのない Mod：JSON のファイルでゲームの値を変える |
| **Bridge**（実験的） | `…modframework.bridge` | この PC の AI クライアントが MCP でゲームを読む。コードのグラフのページとアプリ |

最新のリリースは **フレームワーク 1.4.3**（2026-09-21）です。グラフのエディターが実際に作業できる道具になりました（変数・改名・削除・ゲームに反映されるカラーピッカー・実行するハンドラーの選択）。F1 のウィンドウの **Graphs** ボタンから開け、窓の幅に合わせて組み替わります。**1.4.2** の内容は次のとおりです。キーに答えるグラフが、同じキーに設定を持つほかの Mod の名前を出します（`ModFramework.WhoElseUses`）。同じ日の **1.4.1** は次のとおりです。[Graphs](Graphs-ja) ライブラリ 0.1.0（何かを「する」コードのない Mod）が入り、最初の書き込み操作、Bridge のページのブロックとノードのエディター、グラフが何を変えるかの事前表示と、止めたときの巻き戻しまで揃いました。中核と preloader は 1.4.1、Overrides と Bridge は 0.1.1、Inspector は 1.1.1（History にほかの Mod の変更も並びます）。**1.4.0**（同じ日）の内容は次のとおりです。中核と preloader が 1.4.0、Tool window 1.2.0、Dialogue 1.2.0、Assets 1.2.0、Text 1.1.0、Flags and saves 1.1.0、Inspector 1.1.0、それに新しい [Overrides](Overrides-ja) 0.1.0 と [Bridge](Bridge-ja) 0.1.0 が入っています。コードのない Mod、[操作の登録簿](Operations-ja)、[コードのグラフ](Code-graph-ja)、Inspector のオブジェクトエクスプローラー・Animator・Rigidbody・シーンとレベルが今回の中身です。新しいものはすべて実験的な扱いで、各ページにもそう書いてあります。`main` にあってまだリリースしていないのは、ゲームなしで動くコードのグラフのアプリ（`codegraph-standalone/`）です。1.0.0 以降、公開 API の互換性を壊す変更はメジャーバージョンを上げるときだけにします。

## リンク

- ソースコード、リリース、Issue：[TomXV/dragnwash-modframework](https://github.com/TomXV/dragnwash-modframework)
- Steam ガイド：[日本語](https://steamcommunity.com/sharedfiles/filedetails/?id=3801748578) · [English](https://steamcommunity.com/sharedfiles/filedetails/?id=3801750669)
- リポジトリにある設計の記録：[DESIGN.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/DESIGN.ja.md)、[ROADMAP.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/ROADMAP.ja.md)、[API_PLAN.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/API_PLAN.ja.md)、[CONTENT_POLICY.ja.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.ja.md)（ゲームのものを何まで配ってよいか）、[GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md)、[CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md)
- これを使っている Mod：[Drag'n Wash Localization](https://github.com/TomXV/dragnwash-localization)

この Wiki が、プレイヤーと Mod 作者のためのフレームワークの説明書です。リポジトリの `docs/` には、その裏にある設計と調査の記録を置いています。間違いや足りないところを見つけたら、[Issue](https://github.com/TomXV/dragnwash-modframework/issues) で知らせてください。英語版と日本語版で食い違うときは英語版が新しい内容です。

*非公式のファン制作物で、Gator Dragon Games とは関係ありません。ゲームのファイルは含みません。*

*ロゴは [NotaGames](https://github.com/NotaGames) さんが、ゲームのロゴをもとに描いたものです（許可を得て使用）。*
