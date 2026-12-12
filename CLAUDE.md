# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

**miyaGolf**（旧 Miya Golf Log）— ゴルフのスコアを記録・分析する個人用 PWA。現行バージョン **v5.6**。
**全コードが `index.html` 1ファイルに収まっている**（HTML + CSS + バニラ JS、ビルド工程・依存パッケージ・npm なし）。
リポジトリ：`Yoshimimkinc/miya-golf-log`／公開URL：https://yoshimimkinc.github.io/miya-golf-log/

## 開発・実行・デプロイ

- **実行**：`index.html` をブラウザで直接開くだけで動く。ローカル確認は `start index.html`（Windows）、または `python -m http.server` などで配信してアクセス。
- **ビルド／lint／テスト**：なし。編集 = `index.html` を直接書き換える。フレームワーク・モジュール分割は導入しない方針（1ファイル静的配信を維持）。
- **デプロイ**：`main` に push すると GitHub Pages が自動デプロイ（1〜2分）。
  - ⚠ **Pages のデプロイが「Deployment failed, try again later」で失敗することが頻発する**。空コミット（`git commit --allow-empty`）で再トリガーすれば毎回復旧する。push 後はデプロイ成功まで見届けること。
- **更新の反映**：PWA はキャッシュが残るため、利用者は画面下部の「最新版に更新」(`hardUpdate()`) でキャッシュ削除＋クエリ付きリロード。ダメならタブ開き直し。
- **開発経路が2つある**：この Dropbox フォルダ（PC）と Web 版 Claude（スマホ、`claude/...` ブランチ経由）。**作業開始前に必ず `git fetch` してローカルが origin/main より遅れていないか確認する**こと（過去に65コミット差が生じた実績あり）。

## アーキテクチャ（big picture）

### 画面遷移
10の `<section class="screen">`（`home` / `start` / `play` / `bulk` / `done` / `summary` / `stats` / `notes` / `manage` / `courses`）を `show(id)` で切り替える SPA 風構成。実ルーティングはなく `active` クラスの付け替えだけ。
画面下部に固定ドック（`#dock`）＝タブバー：ホーム/スタッツ/中央の丸ボタン（ラウンド開始）/履歴/メニュー。`home`・`stats`・`manage`・`courses` の4画面で常駐（`body.dockOn` で制御）し、現在タブをハイライト（`show()` が `data-s` で切替）。ドック常駐画面では戻るボタン・右下ホームボタンは非表示。Win95テーマ時はタスクバー見た目（アクティブタブは押し込み表示）。「最新版に更新」ボタンとコース一覧はデータ管理モーダル内。`start`・`play` にも専用の固定ドック（`.sdock`＝戻る/入力開始/スコア表で、`.pdock`＝前ホール/スコア表/次へ/距離表/メニュー。`body.onStart`/`body.onPlay`）。プレー画面の俯瞰はカートナビ風ハーフボード（`buildScMap()`、`.hb`）：行=プレーヤー全員（自分の行を強調）、列=現在ハーフの9ホール＋「計」（ハーフの実打数合計）。現在ホール列を金色ハイライト、ホール番号タップでジャンプ、右下「○○を見る ▸」（`toggleHalf()`、`hbHalf`）で他ハーフを一時表示（再レンダーで現在ハーフに戻る）。
加えてボトムシート型モーダルが3つ：`dataModal`（データ管理）／`playModal`（プレー中メニュー）／`photoModal`（スコアカード写真拡大）。

### 2つの入力モードと統一データモデル
- **ライブ入力**（`play`）：カートナビ風の全員列ボード（`#mpBoard`、`renderMpBoard()`）。自分列（幅広・緑）はスコア＋パットのステッパー、同伴者列はスコアのみ。未入力時は値にパーを淡色表示し、値タップ=パー確定（`mpTap`）、**「次へ」で未入力の全員（自分＋同伴者）をパー確定**（`autoParHere()`、トースト通知）、＋/−は表示値±1（`mpChg`/`mpPutt`。スコア確定時パットは2が自動初期値）。各列に判定チップ（◎○−△□■＋ラベル、スコア色準拠）。OB/1ペナ/FW/事件簿メモは自分専用でボード下。ホール看板風バー＋攻略メモ折りたたみ＋**同ホールの過去事件簿表示**（`pastHoleNotes()`）。
- **スコア編集**（`bulk`）：基本情報（日付=ネイティブdate入力・同伴者・天気）＋スコア表のマスタップ→`qeModal`で修正（確認画面・ラウンド詳細と同一動線）＋事件簿まとめ入力への入口。イベントタグ・振り返りもここ。旧「一括テキスト入力（全18Hまとめ打ち等）」はv7.0で廃止。
- プレー中メニュー「ラウンド設定へ戻る」は `backToSetup()`：現在の `round` を設定画面に書き戻し `setupEditing=true`。この状態の `startRound()` は**スコアを保持したまま設定だけ更新**（Par変更時は実打数を維持するよう rel を換算、`syncOthers()`）。新規開始（`setupStart()`）でフラグ解除。
- 両モードは同じ `holes[]` 配列を編集する。`round.inputMode` は常に `'hybrid'`。相互に行き来でき、データは共有される。

### 中心となるデータ構造（すべてグローバル変数）
- `holes[]`：18要素。各ホール = `{rel, putts, ob, pen, entered, note}`。
  **重要：`rel` は「パー基準の相対スコア」**。実スコア = `PARS[i] + rel`。`entered` が false のホールは未入力扱い。
- **終了予測時刻**：各ホール初入力時に `h.at`（epoch ms）を記録（`enterHole()`）。`round.startedAt` はラウンド開始時刻。`predictEta()` が直近ペース（2〜30分の間隔のみ採用・最大6区間平均、昼休憩など30分超は除外、データ不足時は14分/H）で残りホールを外挿し、ペース行に「終了 HH:MM頃」を表示。`at` はバックアップに含まれMD/CSVには出ない。
- `round{}`：ラウンドのメタ情報（id / date / course / layout / partners / parTotal / pars / mantras / events / review / memo / photo / totals）。
  - **`round.pars`**：ラウンド自身が Par 構成を持つ（未登録コースの MD インポート対応）。Par の解決は `parFromRound()` を使う。
  - **`round.tee`**：ラウンドのティー（フルバック/バック/レギュラー/フロント/レディース）。`COURSE_MASTER[course].yards[tee][section]` にティー別ヤーデージがあるコース（現状仙台クラシックのみ）はプレー画面のホールバーに距離を表示（`holeYards()`）。MD frontmatter `tee:` で往復。
- **`round.others`**：同伴者スコア（`[{name, rels:[18]}]`、relはパー基準・未入力はnull）。`round.partners` のカンマ区切り名から `syncOthers()` が自動生成（スコアは名前でマッチして保持）。プレー画面では全員列ボード（`#mpBoard`）で同時入力（同伴者はスコアのみ）。ハーフボード・スコアカード表（`sideTable` のゲスト行）・MD（スコアカード表に名前行、`parseRoundMd` で往復）に反映。CSVには含まれない。
- **`round.photo`**：スコアカード写真（縮小圧縮した dataURL）。まるごとバックアップに含まれる。MD/CSV には含まれない。
- `PARS[]`：現在編集中の18ホールのパー配列（`currentPars()` / `parFromRound()`）。
- `COURSE_MASTER`：コース定義マスタ。`{courses:{セクション名:[9つのパー]}, layouts:{表示名:[前半, 後半]}}`。コース追加はここを編集。
  登録済み：甲斐ヒルズ / 葛城 / 富嶽 / ホロン / リバー富士 / 菊川 / SIAM CC BANGKOK / SIAM CC PLANTATION（TAPIOCA/PINEAPPLE、SUGAR CANE未登録） / SIAM CC ROLLING HILLS / 仙台クラシック / 広島カンツリー八本松（バック/レギュラーのヤーデージ・HCP入りtips） / 富士宮ゴルフクラブ（A/B 2グリーン。ヤーデージはAグリーン値をバック/レギュラー/レディースで登録、Bグリーン値とHCPはtipsに記載） / LAEM CHABANG（LAKE/VALLEY、MOUNTAIN未登録。Black=フルバック/Blue=バック/White=レギュラー/Red=フロント/Yellow=レディース。コース名はスコアカードからの推定） / その他Par72。
- `HOLE_TIPS`：コース×セクション×ホールごとの攻略コメント（なければパー別の汎用文言）。
- `BASE_MANTRAS` / `EVENT_ITEMS`：マントラ初期値・イベントタグの選択肢。

### 永続化（localStorage のみ・バックエンドなし）
- `miyaGolfRounds`：保存済みラウンドの配列（履歴）。
- `miyaGolfDraft`：入力途中の下書き。`saveDraft()` が操作のたびに自動保存、`restoreDraft()` で復元。
- `miyaGolfMantras`：ユーザー編集したマントラ一覧（改行区切り）。
- `miyaGolfLastBackup`：最終バックアップ日時。未バックアップ検知の警告バナー（`bkWarn`）に使う。
- `miyaGolfAvgWindow`：平均スタッツの集計範囲（`5` / `10` / `25` / `year`）。ホームのタイルとスタッツ画面が連動。
- `miyaGolfTheme`：画面テーマ（`std` / `win95`）。データ管理の「画面テーマ」で切替。`body.win95` クラスでCSSオーバーライド。
- `miyaGolfMantraAdd`：新マントラ一括追加の適用済みフラグ（適用済みバッチ数。`MANTRA_BATCHES` の未適用分を既存の `miyaGolfMantras` の先頭へ順に1回だけ追加する起動時マイグレーション。新しいマントラを配るときは配列にバッチを足す）。
- `miyaGolfSound`：効果音（`on`既定 / `off`）。Web Audioで合成（音源ファイルなし）：ボタン・チップのタップ=スイング音 `sfxSwing()`（captureのclickリスナー、`data-snd="none"`で除外）、「次へ」`nextHole()`=カップイン音 `sfxCup()`。データ管理・プレー中メニューでON/OFF。
- `miyaGolfShareOpt`：シェア画像の表示項目ON/OFF（`{course,date,holes,brd,ob,stats}`）。シェア画像は `shareImage(id)` が編集シート `shareModal` を開き（プレビュー=`drawShare(r,photo,o)` のcanvas、項目チップ・ひとこと・背景写真・写真位置）、「シェアする」`shareSend()` で共有。
- `miyaGolfClubs`：番手別距離表（`{番手:キャリーyd}`）。データ管理／プレー中メニューの「番手別距離表」（`clubModal`）で編集。ヤーデージ登録済みコースのPar3ではホールバーに推奨番手を表示（`clubFor()`）。

### 事件簿→OB/ペナ自動補完
`notePen(note)` が事件簿メモから OB（「OB」、「2回OB」等の回数付き、セーフ/なしは除外）と1ペナ（ペナ/アンプレ/池）を数える。OB/penが0のホールだけ補完：「次へ」時（`penFromNoteHere()`、トースト）・保存時（`roundData()`→`fillPenFromNotes()`）・過去ラウンド一括（データ管理「事件簿からOB・ペナを補完」`fixPenHistory()`、totals再計算）。

### 後方互換の要：`ensureH()` と `normalizeRound()`
- `ensureH()`：古い／不完全なホールオブジェクトの欠損フィールドを補完。**localStorage・インポートから読んだ hole は必ず `ensureH()` を通す**（データ構造を変える時はここを更新）。
- `normalizeRound()`：バックアップ／MD インポートで取り込んだラウンドを補正。旧データ（練習/コンペ区分あり等）もここで互換吸収。

### スタッツ
`statsHtml()` のタイルに OB回数・OBホール率・1ペナ回数（複数ラウンド時は18Hあたり）、下に「OBの影響」表（`obImpact()`/`obCompareHtml()`：OBあり/なしホールの平均vsPar＋OBなしペースの18H換算）。`roundStats()`（1ラウンド）と集計系（ホーム3タイル＋`stats` 画面）。パーオン率・ボギーオン率・平均パット・3パット率・寄せワン率・炎上率（トリプル+以上）・Par3/4/5別平均・推移グラフ・コース別／ホール別平均・バーディ履歴・年間比較など。

### IN→OUT レイアウトのホール番号
`isInOutLayout()` が `layout` に `'IN→OUT'` を含むか判定し、`displayHoleNo()` が表示番号をずらす（後半を1〜9、前半を10〜18と表示）。`displaySideName()` がセクション名を返す。番号・セクション表示まわりを触る時に注意。
小計ラベルは `halfLabel(start,r)`（セクション名からOUT/INを判定）を使う。`totals().out/in` は**プレー順の前半/後半**なので、ラベルを `'OUT'/'IN'` 固定で書かないこと（MD frontmatter の `out:`/`in:` だけは IN→OUT 時に入れ替えて OUTセクション/INセクションの値を出す）。
加えて `perNine()`：9ホールに固有名が付くコース（リバー富士の富士/甲斐/駿河、富嶽の白鳥/宝永など、名前にOUT/INを含まないもの）は各9ホールを1〜9で表示し、`holeLabel()` が「甲斐7」形式のラベルを返す（OUT/IN構成コースは従来どおり「H14」）。事件簿・MD出力・インポートもこのラベル形式に対応。

### 出力・インポート
- **Markdown**（`md()`）：YAML frontmatter（`type: golf_round` ＋ gir_pct・avg_putt・スコア内訳などDataview用数値）＋ JLPGA形式スコアカード（9ホール横並び×2表、記号付き）＋事件簿・振り返り。Obsidian 取り込み前提。ファイル名は `yyyymmdd_コース名_グロス.md`（`mdFileName()`）。
- **MDインポート**（`importMd()` / `parseRoundMd()`）：複数ファイル可。新形式（9ホール横並び表）・旧形式（1行=1ホール表）の両方を読める。→ 携帯⇄PCのObsidian往復編集が可能。
- **まるごとバックアップ／復元**（`exportBackup()` / `importBackup()`）：写真含む完全バックアップJSON。iOS共有シート対応（`navigator.share`）。復元は全置換 or IDマージを選択。
- **CSV書き出し**（`exportCsv()`）：分析用・1行=1ホール・Excel対応BOM付き。

## 編集時の注意

- **バージョン番号は2か所**：画面表示の `.version` div（`miyaGolf vX.X`）と `exportBackup()` 内の `version:` 文字列。上げる時は両方そろえる。
  ⚠ 現状 `exportBackup()` 側が `'2.5'` のまま更新漏れしている（2026-07-07時点）。次にバージョンを上げるとき一緒に直すこと。
- **デザインは `DESIGN_SYSTEM.md` に従う**：カラートークン（`--main` / `--deep` / `--goldsoft` 等）、スコア色の絶対ルール（**アンダー赤 `--under`／オーバー青 `--over`**）、ピル型ボタン・枠線なしカード・絵文字なし、などのトンマナ。
- モバイル前提（`max-width:480px`、ダブルタップズーム抑止）。CSS は `<style>` 内にすべて記述（1行が非常に長いので Edit 時は一意な部分文字列で置換する）。
- 関数はグローバルスコープ、`onclick` 属性から直接呼ぶ素朴な構成。
- 練習/コンペ区分は v4.0 で全廃済み。旧データ・旧MDのインポート互換だけ `normalizeRound()` に残っている。

## リポジトリ内ドキュメント

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（CSS/JSインライン） |
| `DESIGN_SYSTEM.md` | トンマナ・トークン・実装ルール |
| `WORKLOG.md` | v2.6→v5.6 の開発ログ |
| `DEVELOPMENT_SUMMARY.md` | 初期からの設計方針まとめ |
| `icon.svg` / `site.webmanifest` | mgモノグラムアイコン・PWA設定 |

## 未着手の改善候補（保留中）

- **Bグループ**：FWキープ率、ライブのペース表示、ベスト更新演出、天気チップ、同伴者スコア並記
- **Cグループ**：ヤーデージ表示、ティー選択、年間目標、ダークモード
- さらにシームレスな同期が欲しくなったら「GitHub同期」構想あり
