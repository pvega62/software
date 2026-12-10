# 初めてのスウィーピー（Sweepy）実行

> 「初めての自動求職処理を実行し、Sweepyがリアルタイムで求人を検索・確認・評価する様子を見てください。」

ご自身の設定プロファイルを作成しました。このチュートリアルでは、初めてのスウィープ処理を実行し、生成されたレポートを確認します。

## スウィープの実行

1. `sweepy`のクローンが保存されているフォルダでターミナルを開きます。前のステップ以降にターミナルを閉じた場合は、再度開いて`sweepy`に戻ってください。

    ```powershell title="ターミナル"
    cd sweepy
    ```

2. 自分のプロファイルを使用してエンジンを実行します。

    ```powershell title="ターミナル"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepyは`profiles`フォルダ内に`paralegal_nyc.yaml`を含んでいます。短縮形でも使用可能です。

```powershell title="ターミナル"
sweepy --run
```

`--run`は最後に保存したプロファイルを再利用します。

:::tip
ウィザードを使ってプロファイルを作成した場合、Sweepyはそれを`profiles/alex_rivera_paralegal.yaml`という名前で保存します。この名前はご自身の名前と最初の職務タイトルを組み合わせたものです。プリセットのパスの代わりにこのパスを使用してください。
:::

## ターミナル出力の理解

Sweepyは処理中にリアルタイムで進捗状況を表示します。特に操作する必要はありません。ただ見守って待ってください。

下記のターミナル出力はAlexのパラレガルスウィープ（paralegal sweep）によるものです。参考としてご覧ください。正確な数値、ファイル名、スコアは実行ごとに変動します。

```text title="ターミナル出力"
================================================================================
Sweepy v4.0.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 48 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

スウィープにかかる時間は、インターネットの速度、キャッシュ状態、およびプラットフォームの数によって異なります。

ログは結果を変更する3行を出力します：

- **`Country: US`**はSweepyが選択したルートの名前を示します。国が空白の場合は`undetermined`と解釈され、SweepyはIndeedに対してアメリカ合衆国を問い合わせます。
- **`Location filter`**は半径、ZIPコード、および地名辞書が追加した近隣施設の数を出力します。
- **`Coverage gaps`**は何も応答しなかったすべてのソースの名前を示します。ボットチェックの後ろにあるボードがここに表示され、全体のカウントに消え込むことはありません。

### スウィープの各段階

| 階段 | 行われる処理 | 注目すべきポイント |
|:------|:-------------|:------------------|
| **プロフィールの読み込み** | YAML設定ファイルを読み取る | プロフィールのタイトルや所在地が一致しているか確認 |
| **検索** | 各応募者追跡システムに検索リクエストを送信する | 各プラットフォームから返された未加工の投稿数を表示 |
| **検証** | すべてのリンクをチェックし、無効な投稿を削除する | 検証不能な投稿は`unverified`としてマークする |
| **スコア付け** | 履歴書からキーワードを抽出し、各職務のスコアを算出する | キーワードの使用頻度とスコア範囲を表示 |
| **生成** | PDFカードディレクトリやCSVファイルなどの出力フォーマットを作成する | レポートが保存されるファイルパスを表示 |

:::note
Sweepyは、プラットフォームから「ハード404」または「ソフト404」エラーが返された場合、または接続が失敗した場合に投稿を削除する。
レート制限、ボットブロック、一時的なサーバーエラー、タイムアウトは投稿の有効性について何の情報も提供しない。
これらのケースでは、401、403、408、425、429、500、502、503、504のエラーコードが返されるか、または全く応答がない。
Sweepyは投稿内容を実行中に保持し、それを`unverified`としてマークします。
:::

## ファイルの場所を確認する

スウィーピング処理が終了したら、Sweepyのインストール先にある`results`フォルダを開きます。

```powershell title="ターミナル"
Get-ChildItem results
```

そのディレクトリには、今日の日時が記載されたファイルが表示されます。ファイル名には、`export.timezone`で設定されたタイムゾーン（デフォルトではコンピュータの時計）に基づく実行時間が記録されています。

```text title="ターミナル出力"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[Windows でのクイックオープン]
ファイルエクスプローラーでPDFファイルをダブルクリックするか、ターミナルで以下のコマンドを実行してすぐに開きます。

```powershell title="ターミナル"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## 毎日のスウィーピング処理の実行

Sweepyでは毎日のスウィーピング処理がサポートされています。新しい投稿を取得するために、毎朝同じコマンドを実行してください。

```powershell title="ターミナル"
sweepy --run
```

新しい投稿が見つかると、ファイル名に日時が追加されます。そのため、新しい実行でも以前の結果を上書きすることはありません。新しい投稿がない場合は、`No new postings since your last sweep`が表示され、`results`はそのまま残ります。時間が経つにつれて、`results`フォルダにはジョブ検索の完全な履歴が蓄積されます。

:::tip[毎日のスイープを自動化]
Windowsでは、毎朝8時にスウィーピング処理を実行するスケジュールタスクを作成できます。macOS/Linuxでは`cron`ジョブを使用します。[コマンドラインの参考](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md#schedule-daily-runs)では、これらの方法の両方について説明しています。
:::

最初の自動化スウィーピング処理が完了しました。次に、PDFファイルを開いてマッチング結果とカラーバッジを確認してください。

**[結果レポートを開く](https://pvega62.github.io/software/ja/docs/sweepy/understanding-results.md)。**
