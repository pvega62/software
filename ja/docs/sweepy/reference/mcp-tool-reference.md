# Sweepy MCPツールリファレンス

> Sweepy MCPの18個のツールすべてを参照できます。各ツールのパラメータ、デフォルト値、返されるペイロード、およびMCPの動作に関するヒントが記載されています。

`server.py`に記載されているMCPサーバーは17個のツールを提供しています。[MCP統合](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-integration.md)ページでは登録方法や一般的なワークフローについて説明しています。このページでは各ツールの処理内容が一覧表示されているため、アシスタントが実行する前にその動作を予測できます。

## レスポンスペイロード

各ツールはテキストコンテンツブロック内でJSON形式の文字列を返します。成功した場合のペイロードは`"status": "ok"`で始まり、失敗した場合のペイロードは`"status": "error"`で始まり、失敗原因を説明する`message`が含まれます。また、失敗した処理については`job_id`および`sweep_status: "failed"`も報告されます。

アシスタントは`tools/call`のリクエストを使ってツールを呼び出します。この処理には長時間の待機時間が伴います。

```json title="リクエスト"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/alex_rivera_paralegal.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="応答（一部が切り捨てられている）"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Paralegal",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

完全なペイロードには`top_roles`、`job_ids`、`skipped_sources`、`debug_log`が含まれます。

## 検索APIツール

###`site_search`

プロファイルのボードスコープ `site:` 検索を ATS ホスト全体で実行します。ATS ドメインに対する 1 回のクエリで、ディレクトリから漏れた雇用主の求人を検出できます。

| パラメータ | 種類 | デフォルト | 説明 |
|:----------|:-----|:--------|:------------|
| `titles` | 文字列 | `""` | タイトルはコンマで区切る。空欄の場合は、プロファイル自身のタイトルが使用される。 |
| `location` | 文字列 | `""` | クエリに含める箇所。 |
| `hosts` | 文字列 | `""` | カンマ区切りのホスト名：`greenhouse`,`lever`,`ashby`,`recruitee`,`personio`,`workday`,`rippling`. それらすべてを空のクエリにする。 |
| `limit` | 整数 | `50` | 表示される投稿の最大数。 |

返品`postings`,`queries_spent`,`cache_hits`,`providers`、および`notes`. このツールは読み取り専用だ。検証済みの内容を`import_jobs`.

オペレーティングシステムのシークレットストア内に検索キーが必要であり、これは`Sweepy's Toolbox → Set up API search`. それがなければ、ツールは`configured: false` また、失敗するのではなくフォールバックに名前を付けるため、エラーとして扱うのではなく、そのことを報告する。Sweepyは、WindowsではDPAPI、macOSではKeychain、LinuxではSecret Serviceを使用してキーを保存し、プロファイルには決して書き込まない。`SWEEPY_BRAVE_KEY`,`SWEEPY_TAVILY_KEY`、または`SWEEPY_SEARXNG_URL` 環境設定はストアの設定よりも優先される。

このツールは、プロバイダをプロファイル名と呼び、そして`providers` 回答には、誰が答えたかが記載されている。セルフホスト型のSearXNGにはキーは必要ない。プロファイルはベースURLを保持しているため、`configured` シークレットストアに何も格納されていない場合、そのプロバイダーについてはこれが当てはまる。

レポート`queries_spent` 結果を伝える際：Braveキーには月額20ドルのクレジットが付与され、Tavilyキーにはカードなしで1,000クレジットが付与され、セルフホスト型のSearXNGは無料で回答が得られる。

## 動作ヒント

Sweepyは各ツールに対して4つのMCPアノテーションを定義しています。互換性のあるホストはこれらのヒントを読んだ後にツールを実行します。

| ヒント | 意味 |
|:-----|:--------|
| `readOnlyHint` | この処理による変更は永続化されません。 |
| `destructiveHint` | この処理ではファイル、プロフィール、履歴が上書きまたは削除される可能性があります。 |
| `idempotentHint` | 同じ処理を繰り返しても同じ結果になります。 |
| `openWorldHint` | この処理はローカルマシンを超えて実行されます。 |

| ツール | 読み取り専用 | 破壊的 | 非再帰的 | オープンワールド（外部システムとの連携可能） |
|:-----|:----------|:------------|:-----------|:-----------|
| `engine_catalog` | はい | いいえ | はい | いいえ |
| `configure_engines` | いいえ | はい | はい | いいえ |
| `create_profile` | いいえ | はい | はい | いいえ |
| `profile_interview_questions` | はい | いいえ | はい | いいえ |
| `create_profile_from_interview` | いいえ | はい | はい | いいえ |
| `set_portfolio` | いいえ | はい | はい | いいえ |
| `run_sweep` | いいえ | はい | いいえ | はい |
| `get_sweep_status` | いいえ | いいえ | はい | いいえ |
| `get_jobs` | いいえ | いいえ | はい | いいえ |
| `submit_judgments` | いいえ | はい | はい | いいえ |
| `import_jobs` | いいえ | はい | はい | はい |
| `render_report` | いいえ | はい | はい | いいえ |
| `get_results` | はい | いいえ | はい | いいえ |
| `export_report` | いいえ | はい | はい | いいえ |
| `clear_history` | いいえ | はい | はい | いいえ |
| `convert_document` | いいえ | はい | はい | いいえ |
| `convert_docx` | いいえ | はい | はい | いいえ |

## エンジンおよびインタビューツール

### `engine_catalog`

エンジンやボードの選択に関する情報を報告する。ただし、実際の選択は行わない。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | 保存されたプロフィール。このプロフィールに基づき、どの国や州のボードが利用可能かが決定される。 |
| `location` | 文字列 | `null` | プロフィールが存在する前に判断を行うための基準（例：`"Sydney, Australia"`）。保存されたプロフィールの場所よりも優先される。 |
| `country` | 文字列 | `null` | ISOコードまたは国名（例：`"GB"`）。`search.country`よりも優先される。 |

`engines` を返す（ボード情報、機能、インストール状況、事前チェック結果）；`locale_boards`（各国のボードごとに1行で`serves_country`および`serves_place`を表示）、`native_readers`（その国で利用可能なシード数）、`profile`（パスを指定した場合）、`guidance`。
すべての`locale_boards` rowにはまた、`currency`,`market`,`search`、および`regions`, そうすれば、選ぶ前にそのボードがどのような内容を扱っているか確認できる。`regions` 地方教育委員会が自らの管轄範囲を次のように定めている：`alberta` 回答は以下のものに限る`AB`、および`jobswa` ～専用`WA`. その`site_search` このブロックは、プロファイルのプロバイダーに対して検索認証情報が設定されているかどうか、どのプロバイダーか、およびプロファイルが使用する実行間隔を報告する。

`configure_engines` または `create_profile` の前に呼び出す。OpenRolesは`seeded_boards`をオプションで返す。プロフィールは`sources.seed_lists.enabled`がtrueの場合のみこれらを読み取る。そうでない場合は、ユーザーに会社名を入力してもらう。

### `configure_engines`

保存されたプロフィールにエンジンおよびボードの設定を適用する。Sweepyがファイルを書き込む前にアダプターによる事前チェックが実行される。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | 必須 | 変更対象の保存済みプロフィール。 |
| `engines` | 文字列配列 | `null` | 有効にするエンジンのID。`sources.enabled`を置き換える。省略したエンジンは無効となる。現在のリストを再利用する場合は未設定のままにする。 |
| `boards` | オブジェクト | `null` | 各エンジンごとの選択肢（例：`{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`）。`"engine:board"`文字列のリストでも構いません。 |
| `locale_sites` | 文字列配列 | `null` | 有効にする国別ボードのID。`["reed"]`や`["ethical"]`のような値を指定する。各IDはプロフィールの国に対応していなければならない。 |
| `sources_config` | オブジェクト | `null` | その他の`sources`設定。`{"keyed_api": {"providers": ["adzuna"]}}`のような値を優先してマージされる。 |
| `dry_run` | ブール値 | `false` | プランを検証し、ファイルを書き込まずにその結果を報告する。|

`profile_path`、`enabled_engines`、`boards_in_use`、`locale_boards`、`engines_not_enabled`、`routing`、書き込まれた `sources` ブロック、および `dry_run` を返します。

### `profile_interview_questions`

ウィザードが出した質問内容を順番通りに返す。これにより、アシスタントがチャット内で同じインタビューを実行できる。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | 保存されたプロフィール。その回答内容がすべてのデフォルト値の元となる。|

`questions`を返し、それぞれに`id`、`label`、`writes_to`、`answer_type`、`hint`、`required`、`default`、`choices`が含まれます。Sweepyでは`name`、`titles`、`location`、`resume_path`のみが必要です。オプションの`zip`質問は郵便番号で対象範囲を絞り込みます。`radius`質問はその郵便番号、または`location`に記載された都市名を基準に範囲を決めます。メトロスウィープ機能は都市名のみを使います。米国以外の郵便番号には、`python tools/fetch_geo_data.py --postal <CC>`で一度作成した国別テーブルが必要です。そのテーブルがない場合、半径は都市名を基準に設定されます。

### `create_profile_from_interview`

質問IDに基づいてインタビューの回答内容からプロフィールを作成する。このファイルはウィザードが保存した構造と同じ形式を使用する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `answers` | オブジェクト | 必須 | 回答すべき質問ID（例：`{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`）。|
| `profile_path` | 文字列 | `null` | 更新対象の保存済みプロフィール。その回答内容が質問者が省略したすべての項目を補う。|
| `output_filename` | 文字列 | `null` | カスタムのパス。デフォルト値は保存済みプロフィール、新規の場合は`profiles/{name}_{title}.yaml`。|

`profile_path`、`enabled_engines`、`engines_not_enabled`、`resume_tracks`、履歴書データ、およびポートフォリオの状態を返す。

## プロフィールおよびスウィープツール

### `create_profile`

有効な各エンジンを検証した後、YAMLファイルにプロフィールを書き込む。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `name` | 文字列 | 必須 | プロフィールに記載されているフルネーム。 |
| `titles` | 文字列配列 | 必須 | 目標とする職務タイトル（例：`["Paralegal", "Legal Assistant"]`）。|
| `location` | 文字列 | 必須 | 目標とする所在地（例：`"New York, NY"`）。|
| `resume_path` | 文字列 | 必須 | PDFやDOCX形式の履歴書のパス。|
| `resume_tracks` | オブジェクトの配列 | `null` | 各履歴書トラックにつき1件のエントリがあり、それぞれに`name`およびオプションとして履歴書`path`が含まれます。Sweepyは、各投稿をそれがルーティングされたトラックに基づいて評価します。 |
| `portfolios` | オブジェクトの配列 | `null` | ポートフォリオのエントリ。各エントリには、オプションとして`track`、`url`、`path`、`pieces`のいずれかが含まれる。 |
| `pieces_per_card` | 整数 | `3` | 各カードにリストされているポートフォリオの件数（1～10件）。 |
| `remote_only` | ブール値 | `false` | 結果を100％リモートワーク可能な職種に限定する。 |
| `include_hybrid` | ブール値 | `true` | ハイブリッドロールを結果に含める。 |
| `min_salary` | 整数 | `0` | 年間基本給の最低額。0は最低額なしを意味する。 |
| `must_have_skills` | 文字列配列 | `null` | マッチングを向上させるスキル用語。 |
| `synonyms` | 配列の配列 | `null` | `[["docs-as-code", "documentation as code"]]` のような、互換可能な用語群。 |
| `boards` | オブジェクト | `null` | ウィザードのピッカーが返す形式（例：`{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`）に従った、各エンジンごとの選択肢の一覧。`"engine:board"`文字列のリストでも構いません。 |
| `engines` | 文字列配列 | `null` | 有効にするエンジンのID（例：`["jobspy", "ats", "keyed_api"]`）。`sources.enabled`を置き換えます。 |
| `locale_sites` | 文字列配列 | `null` | オンにするためのナショナルボードID（例：`["reed"]`）。各IDはプロフィールの国に対応していなければならない。 |
| `custom_platforms` | オブジェクトの配列 | `null` | 追加ドメイン（各ドメインには`name`および`domain`が含まれ、例：`[{"name": "Dice", "domain": "dice.com"}]`） |
| `platforms` | オブジェクト | `null` | プラットフォーム情報はプロフィールの`platforms`ブロックに統合されています。 |
| `sources_config` | オブジェクト | `null` | エンジンの選択内容が`sources`ブロックに統合されています。すべてのエンジンは書き込み前に検証されます。 |
| `cache_config` | オブジェクト | `null` | キャッシュ設定: `enabled` および `ttl_seconds`。 |
| `orchestrator_config` | オブジェクト | `null` | タイムアウト設定およびサーキットブレーカー設定。 |
| `history_config` | オブジェクト | `null` | スウィープ処理でどの投稿をスキップするかを制御する設定。 |
| `job_tracking` | ブール値 | `true` | CSVにジョブ追跡用の列を追加し、以前の値も引き続き保持する。 |
| `export_formats` | 文字列配列 | `["pdf", "csv", "json"]` | `pdf`、`csv`、`json`の任意の組み合わせ。 |
| `output_dir` | 文字列 | `null` | スウィープ処理に使用するファイルの保存先フォルダー。デフォルトは`results`です。 |
| `timezone` | 文字列 | `null` | レポートファイル名の後ろに表示される時刻情報。これはIANA名または`±HH:MM`オフセットとして機能する。デフォルトではマシンのタイムゾーンが使用される。 |
| `report_config` | オブジェクト | `null` | `style`, `cards_per_page`, `max_cards`, `max_postings`。`0`は`max_cards`に対して「無制限」を意味する。 |
| `assessment` | ストリング | `"agent"` | レポートゲート（Report Gate） `agent`は、いずれかのカードが単独でキーワードと重複している場合にレポートの表示をブロックします。 `keyword`は、キーワードのみを使用したレポートの作成を許可します。 |
| `output_filename` | 文字列 | `null` | カスタムのパス（Custom path）。デフォルトは`profiles/{name}_{title}.yaml`です。Sweepyは両方の部分を小文字に変換し、英数字以外のすべての文字を`_`で置き換えます。 |

`orchestrator_config` は `timeout_per_source_seconds`、`parallel_engines`、`engine_stagger_seconds`、および `failure_threshold` と `cooldown_seconds` を持つ `circuit_breaker` オブジェクトを受け取ります。新しい MCP プロファイルでは `sources.routing.enabled: true` がデフォルトで有効になります。

`history_config`は`enabled`、`retention_days`、`match`、`path`を受け取ります。`retention_days`はデフォルトで`4`になります。`match`は`url`または`url+role`を受け取ります。`path`はデフォルトで`~/.sweepy/history.db`になります。

`portfolios` では、オンラインのURL、ローカルに保存されたPDFファイル、Markdownファイル、テキストファイル、またはHTML形式のファイルを受け付けます。各トラックごとに別々のポートフォリオを管理するために、エントリー内で`track`という名前を指定してください。その後、選択したコンテンツを`submit_judgments`に`portfolio_highlight`として渡します。[`set_portfolio`](#set_portfolio)を使用すると、既存のプロフィール内のポートフォリオを変更できます。

`profile_path`、`enabled_engines`、`engines_not_enabled`、および新しいプロフィールの`resume_documents`を返します。各履歴書エントリは、その`path`とそれを使用しているトラックを報告しますが、解析されたテキストは含まれません。

### `set_portfolio` \{#set_portfolio\}

保存されたプロフィールで提出されたポートフォリオを追加または置き換えます。ユーザー名の後にポートフォリオと呼ぶ処理の直後にこの処理が実行されます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | 必須 | 既存のプロフィールファイルのパス YAML |
| `portfolios` | オブジェクトの配列 | `null` | 追加するエントリー。`track`がないエントリーはすべてのトラックに適用されます。`replace`を空のリストとして渡すと、すべてのポートフォリオが削除されます。 |
| `replace` | ブール値 | `false` | 新しいポートフォリオを追加する前に、保存されていたポートフォリオを削除します。`false` 新しいエントリの名前が既存のエントリと重複しない場合は、そのトラックの保存データを保持します。 |
| `pieces_per_card` | 整数 | `3` | カードごとに表示されるポートフォリオの件数（1～10）。未設定の場合は保存された値のまま保持する。 |

`portfolios`、`pieces_per_card`、または両方を渡します。各エントリには、任意の`track`、`url`または`path`、および`{title, url, tags}`の`pieces`リストを指定できます。

`profile_path`、`resume_tracks`、`portfolio_configured`、`portfolio_sources`、`portfolio_pieces_per_card`、`portfolio_guidance`を返します。プロフィールにポートフォリオがない場合は、`portfolio_guidance`でユーザーに何を尋ねるべきかが示されています。

### `run_sweep`

5段階のパイプラインを開始し、確定的なキーワードの重複スコアを返します。LLM（大規模言語モデル）の判断は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロフィールのパス YAML。省略された場合、Sweepyは最後に保存されたプロフィールを使用し、次に`profiles/`にある最新のプロフィールを使用し、その後はディスク上の最初の従来型のプロフィール（`profiles/custom_profile.yaml`、`profiles/paralegal_nyc.yaml`、`config.sample.yaml`）を使用する。 |
| `deduplicate` | ブール値 | `true` | この実行処理において、重複するURLや異なる掲示板からのマッチする投稿を統合する。 |
| `include_seen` | ブール値 | `false` | 以前のスキャン結果を報告し、その履歴を更新する。 |
| `include_dead` | ブール値 | `false` | 過去24時間以内に「死亡」と確認された投稿を再チェックする。 |
| `wait_seconds` | 整数 | `45` | コールが進捗を返すまでの最長待機時間。範囲は0から600です。 |
| `timestamp` | string | `null` | レポートファイル名に使用されるユーザーのローカル時間。形式は`YYYY-MM-DD-HHMMSS`またはISO 8601です。アシスタントが会話から既に把握している時間を渡し、各レポートにはサーバーの時間ではなくユーザーの時間が表示されます。 |

ライブスキャン処理は、クライアントのタイムアウトよりも長時間かかることが多い。このギャップを埋めるために、パイプラインはバックグラウンドスレッドで実行される。`sweep_status: "running"`を返す呼び出しには`job_id`も含まれており、そのIDを`get_sweep_status`に渡す。ステータスが`completed`になるまでそのIDを保持する。

同じプロフィールとフラグを持つ2回目の呼び出しは、新たなジョブを開始するのではなく、既に実行中のジョブに追加されます。サーバープロセスは常に実行状態を維持しなければなりません。スウィープジョブのIDはメモリ内にリアルタイムで保持されており、再起動するとこれらのIDは削除されます。

3つのペイロードのうちの1つを返します：

- 実行中：`sweep_status`、`job_id`、`progress`。これに`step`、`total`、`label`、`elapsed_seconds`、`debug_log`、`message`が含まれます。
- 完了済み：`sweep_status`、`job_id`、`discovered_count`、`new_count`、`previously_seen_count`、`active_count`、`top_match`、`top_roles`、`reports`、`job_ids`、`card_count`、`assessed_count`、`assessment_mode`、`assessment_required`、`skipped_sources`、`refusals`、`routing`、`elapsed_seconds`、`debug_log`、`message`。`top_roles`には最初の5つの役割が含まれています。
- 失敗: `status: "error"`, `message`, `job_id`, `sweep_status: "failed"`.

プロフィールパスが欠落しているか読み取れない場合、ジョブの開始前にエラーが発生します。このエラーには`job_id`というマーカーは含まれていません。

発見されたすべての投稿が重複している場合、`previously_seen_count`は合計数を報告し、`active_count`は0を報告します。`include_seen`を`true`に設定して`run_sweep`を呼び出し、それらを確認します。

MCPスウィープ（Sweep）はコマンドラインと同じアーティファクト名を書き出し、`results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf`および対応する`.csv`、`.json`ファイルに`mcp`マーカーを追加します。CLIやウィザードの実行ではマーカーなしで名前を書き出すため、フォルダーには各レポートを生成したパスが表示されます。`timestamp`を渡してファイルにユーザー自身の日時をスタンプします。これがない場合、Sweepyはプロフィールの`export.timezone`から時刻を読み取ります。

ウィザード、CLI、`run_sweep`はすべて`run_sweep_pipeline`を呼び出すため、同じリストから同じファイルが書き出されます。PDFは`report_limit`で総数を表示し、1ページ目に全件数が記載されます。CSVおよびJSONはすべてのロールを同じ順序で保持します。マッチしないスウィープでも、要求されたすべての形式でファイルが書き出されます。

### `get_sweep_status`

`run_sweep`が開始したスウィープの進捗状況を待ちます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep`からのスウィープID。最新のジョブの値をデフォルトとする。 |
| `wait_seconds` | 整数 | `45` | コールが進捗を返すまでの最長待機時間。範囲は0から600です。 |

各レスポンスは、対応する`run_sweep`結果と同じフィールドを返します。欠落または未知の`job_id`は、`run_sweep`を参照するエラーを返します。

完了したスウィープでは、そのカードもライブセッションに読み込まれるため、`get_jobs`、`submit_judgments`、`render_report`は`completed`のステータスが「完了」になった後に処理を実行します。

### `get_jobs`

現在のセッションに保持されているカードレコードを、キーワードの重複度または提出されたマッチスコアに基づいてランク付けして返します。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むためのプロフィール識別子（例：`alex_rivera_paralegal`）。 |
| `results_dir` | 文字列 | `"results"` | `report_session.json`を格納しているフォルダー。 |
| `limit` | 整数 | `null` | 返すカードの数。省略するとすべてのカードが返されます。Sweepyは最低1枚を返すようにしています。 |
| `needs_description` | ブール値 | `null` | `true`は投稿内容のないカードのみを返す。`false`は投稿内容のあるカードのみを返す。 |

アクティブなプロフィールの`count`、`session_count`、`needs_description_count`、`jobs`、および履歴書文書を返します。スウィープが実行中は、ペイロードに`sweep_status`、`running_job_id`、`progress`、およびそのスウィープ以前のカードを警告する`message`が追加されます。
プロフィールとは異なる通貨で価格が設定されているカードには、さらに`converted_currency`,`converted_min_amount`,`converted_max_amount`,`converted_period`,`fx_rate`,`fx_as_of`、および`converted_comp`.`min_amount`,`max_amount`、および`currency` 投稿された通りのまま表示されるため、変換された数値は表示レイヤーであり、決してフィルターにはならない。

#### 履歴書文書

`resume_documents`は、各履歴書ファイルについて1件の情報をリストアップします。 各エントリでは、そのファイルを使用した件数（`path`）、そのファイルを使用したプログラムやアプリケーションの数（`tracks`）、そして解析されたドキュメントの内容（`text`）が報告されている。 ファイルを共有するトラックはすべて1つのエントリを共有するため、Sweepyはテキストを繰り返し表示することはありません。 ペイロードはまた、`resume_default_path`、`resume_configured`、`resume_guidance`といった値も報告しています。

アシスタントがそのテキストを評価します。プロフィールの`must_have_skills`および`synonyms`はキーワードの一致を判断するための基準となります。評価は候補者ではなく、これらの情報に基づいて行われます。

アシスタントは採用担当者がファイルを読む方法でファイルを読み取ります。転職可能なスキル、範囲、経験年数、専門分野、使用ツール、および各項目の背景情報を考慮して評価を行います。その後、採用管理システム（ATS）がファイルを解析する方法に従って評価を行います：

- 標準的な`Experience`または`Skills`セクションにある用語は証拠として扱われます。
- 表、ヘッダー、フッター、画像、または2列のサイドバー内の同じ用語は候補者には伝わらない可能性があるため、評価値は低くなります。
- アプリケーションリンクから採用管理システムの種類（Workday、Greenhouse、Lever、Ashby、iCIMS、Taleo、Workable、SmartRecruitersなど）が判明した場合、アシスタントはそれを明記します。
- パーサーが処理できない部分は、そのカード内に「`concerns`」として記載されます。

誤って存在しない、または読み取れないファイルがある場合、`text`というエラーメッセージが表示されず、何のエラーも発生しません。そのファイルパスは依然として表示されるため、アシスタントは問題を報告することができます。

### `submit_judgments`

アシスタントの評価内容を1枚のカードにまとめるか、一括して処理する。変更されるのはnullでないフィールドのみです。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep` または `get_jobs` からの安定版カード ID。`judgments` を指定しない限り必須。|
| `match_pct` | 整数 | `null` | 0から100までのマッチ率。まず`resume_documents`を読み取り、その後、投稿に含まれるATS（Application Tracking System）が解析する方法でファイルを評価する。この処理により、カードのラベルが`MATCH`に変更される。 |
| `resume_track` | 文字列 | `null` | カードに表示する履歴書情報のトラック。 |
| `resume_color` | 文字列 | `null` | そのトラックのバッジカラー。 |
| `domain` | 文字列 | `null` | カードに表示されるロールのドメイン。|
| `summary` | 文字列 | `null` | カードの要約テキスト。 |
| `requirements` | 文字列 | `null` | 要求事項のテキスト。 |
| `alignment` | 文字列 | `null` | 経歴書の証拠情報を求人内容に結びつけるための要素です。 |
| `concerns` | 文字列 | `null` | 候補者に不利となる要素。満たされていない要件、経験年数のギャップ、専門分野の不一致、オンサイトでの期待との差異、最低賃金を下回る給与、またはパーサーが処理できないデータなど。 |
| `has_extended_response` | ブール値 | `null` | 書面による回答が必要な投稿を示すフラグ。 |
| `app_format` | 文字列 | `null` | ポータルやメールなどのアプリケーション形式。 |
| `comp` | 文字列 | `null` | 給与関連の情報。 |
| `benefits` | 文字列 | `null` | メリットの説明欄。 |
| `page_theme` | 文字列 | `null` | カードテーマのオーバーライド。 |
| `portfolio_fit` | 整数 | `null` | 0から100のポートフォリオスコア。このカードでは`PORTFOLIO FIT`として表示されます。 |
| `portfolio_highlight` | 文字列 | `null` | このアプリケーションで送信するデータの名称です。この情報がないカードは、プロフィールに保存されているデータを示します。 |
| `description` | 文字列 | `null` | スウィープ処理で解析できなかったカードのURLから読み取られた投稿内容。 |
| `judgments` | 配列 | `null` | 判断対象の一覧で、各項目には`job_id`およびそれに続く任意のフィールドが含まれます。| `job_id`とは組み合わせないでください。

プロフィールではなく、書類そのものを評価します。`get_jobs`は解析した履歴書の文章を`resume_documents`で返しますが、`must_have_skills`と`synonyms`はキーワードのみを渡します。サイドバーの図にあるスキルなど、パーサーが読み取れない情報は`concerns`に記録します。

マージされたカードは`job`として返されます。バッチ処理では`applied`、`jobs`、`rejected`が返され、`rejected`はセッション内にIDが存在しないエントリの名前を示します。

### `import_jobs`

独立した調査で発見・検証されたロール（役割）を追加する。Sweepyではデフォルトでこれらのロールを確認しない。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `jobs_json` | 文字列 | 必須 | JSON カードレコードの配列。 |
| `validate` | ブール値 | `false` | インポートする前に、各URLをリンクチェッカーで処理する。 |

`imported`および`skipped`を返します。レートリミットやボット保護の応答は未検証と見なされるため、投稿が無効になったことを証明するものではありません。

### `render_report`

現在のセッションからカードのPDFをレンダリングします。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むために使用されるプロファイル識別子。 |
| `results_dir` | 文字列 | `"results"` | デフォルトの出力結果および保存されたセッション用のフォルダー。 |
| `output_filename` | 文字列 | `null` | 明示的なPDFパス。これはワークスペース内に存在しなければならない。空の値の場合、`{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf`が`results_dir`に書き込まれる。この名前はコマンドラインの日付付き名前と一致し、`mcp`マーカーが追加される。 |
| `playbook` | 文字列 | `""` | 平文のストラテジーノートです。Sweepyは`&`や角括弧をエスケープし、`**bold**`を太字で表示します。改行はそのまま行区切りとして扱われます。Sweepyはテキストをセッションに保存するため、後で同じセッションを使用すると保存されたテキストが再利用されます。保存されたテキストがない場合、空の値が使用され、決定論的なプレイブックが生成されます。 |
| `timestamp` | string | `null` | デフォルトファイル名に使用されるユーザーのローカル時間。`YYYY-MM-DD-HHMMSS`またはISO 8601形式で表されます。`output_filename`が空の場合にのみ適用されます。 |

`pdf_report`、`pages`、`card_count`、`pdf_cards`、`pdf_limit`、`playbook_saved`を返します。`card_count`はセッション内のすべてのカードの数をカウントします。`pdf_cards`はPDFに印刷されたカードの数をカウントし、`pdf_limit`は`report_limit`からの結果を報告します。

プロフィールはデフォルトで`report.assessment: "agent"`に設定されており、いずれかのカードにキーワードの重複がある場合にはレンダリングがブロックされます。エラーメッセージには`unassessed_job_ids`と`unassessed_titles`が記載されているため、アシスタントはどのように判断すべきかを把握できます。`report.assessment: "keyword"`を設定すると混合されたレポートが許可され、`SWEEPY_REQUIRE_JUDGMENTS=1`を設定するとすべてのプロフィールにこの制限が適用されます。`export_report`については…（テキストが途切れています）。

## 結果表示ツールおよび履歴管理ツール

### `get_results`

ディスクから最新のスウィープ処理結果（JSON）を読み取る。発見処理やスコアリング処理は再実行されない。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 結果ファイルをフィルタリングするプロファイル識別子です。最新の結果ファイルを読み取るにはこれを省略してください。 |
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されるフォルダ。 |
| `limit` | 整数 | `10` | 返すトップロールの数。範囲は1から100までです。 |

`result_file`、`pdf_report`、`csv_report`、`total_roles`、`top_roles`を返します。各ロールには`title`、`company`、`location`、`match_score`、`match_kind`、`resume_track`、`domain`、`url`、`playbook`が含まれています。

「`KEYWORD OVERLAP`」とラベル付けされたスコアは、最初の処理で得られる決定的な値です。マッチとして提示する前には、「`get_jobs`」および「`submit_judgments`」を使用してください。

### `export_report`

既存のスウィープデータからレポートファイルを再構築する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `json_source` | 文字列 | `null` | スウィープデータのパス。`profile_stem`よりも優先される。 |
| `profile_stem` | 文字列 | `null` | 最新のマッチングデータを検索するためのプロフィール識別子。 |
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されるフォルダ。 |
| `formats` | 文字列配列 | `["pdf"]` | 出力形式：`pdf`、`png`、`csv`、または`json`。 |
| `candidate_name` | 文字列 | `"Job Seeker"` | PDFヘッダー内の名前。 |
| `output_dir` | 文字列 | `null` | 出力フォルダ。デフォルトではソースファイルが保存されているフォルダになる。 |
| `job_tracking` | ブール値 | `null` | CSVエクスポートにジョブ追跡用の列を追加する。プロフィールの`export.tracking`設定に従う場合は未設定のままにする。 |

`source_file`、`roles_exported`、`pdf_cards`、`pdf_limit`、`generated`、`errors`を返します。リクエストにこれらのフォーマットが含まれている場合、`generated`オブジェクトには`pdf`、`pdf_pages`、`png`、`csv`、`csv_rows`、`json`が格納されます。`pdf_cards`はPDFに印刷されたカードの数をカウントし、`pdf_limit`は`report_limit`から取得したデータの名前を付けます。PNG形式のリクエストではPDFが先にレンダリングされます。JSONの出力結果は`{stem}_export.json`に書き込まれ、元のスウィープファイルを上書きすることはありません。このツールは`profiles/<stem>.yaml`を読み取ります。PDFにはスウィープのメインヘッド、ポートフォリオのルーティング情報、およびその上限値が記載されています。CSVファイルにはすべての行が保持されます。

### `clear_history`

報告済みの投稿内容を削除し、次のスウィープで再度処理できるようにする。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロフィールのパス。 |
| `profile_stem` | 文字列 | `null` | プロフィール識別子（例：`alex_rivera_paralegal`）。 |

リクエストに応じて`scope`、`cleared`、`remaining`が返される。スウィープ後にこれらのパラメータを指定しない場合、使用されたプロフィールの情報がクリアされる。再起動後は`profile_path`または`profile_stem`を指定する必要がある。

## ドキュメント変換ツール

### `convert_document`

`.docx`、`.doc`、`.txt`、`.md`、`.pdf`をPDF形式に変換します。PDFソースファイルはそのまま処理されます。レガシーな`.doc`形式のファイルにはMicrosoft Wordが必要です。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `document_path` | 文字列 | 必須 | 変換対象のファイルのパス。 |
| `pdf_path` | 文字列 | `null` | 出力ファイルのパス。デフォルトではソースフォルダになる。 |

`pdf_path`および`source_path`が返される。

### `convert_docx`

DOCX形式の履歴書を`python-docx`および`reportlab`を使用してPDFに変換する。Microsoft Wordが利用可能な場合は、`docx2pdf`を使用する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `docx_path` | 文字列 | 必須 | `.docx`ファイルのパス |
| `pdf_path` | 文字列 | `null` | 出力パス。デフォルトではDOCXフォルダに保存される |

`pdf_path`を返す

## パスの記述方法

出力結果はSweepyフォルダ内に保存される。`SWEEPY_ALLOW_EXTERNAL_WRITES`を`1`に設定しない限り、そのフォルダ外に保存すると失敗する。プロセスが開くことができる任意のパスを指定できる
