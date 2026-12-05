# Sweepy MCPツールリファレンス

> Sweepy MCPの13個のツールすべてを参照できます。各ツールのパラメータ、デフォルト値、返されるペイロード、およびMCPの動作に関するヒントが記載されています。

`server.py`にあるMCPサーバーは13個のツールを提供しています。[MCP統合](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-integration.md)ページでは登録方法や一般的なワークフローについて説明しています。このページには各ツールの処理内容がリストアップされているため、アシスタントが実行する前にその動作を予測できます。

## レスポンスペイロード

各ツールはテキストコンテンツブロック内でJSON形式の文字列を返します。成功した場合のペイロードは`"status": "ok"`で始まり、失敗した場合のペイロードは`"status": "error"`で始まり、失敗原因を説明する`message`が含まれます。また、失敗した処理には`job_id`および`sweep_status: "failed"`も報告されます。

アシスタントは`tools/call`のリクエストでツールを呼び出します。この処理には長時間の待機時間が伴います。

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

```json title="応答、切り捨てられた"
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

## 動作ヒント

Sweepyは各ツールに対して4つのMCPアノテーションを定義しています。互換性のあるホストはこれらのヒントを読んだ上でツールを呼び出します。

| ヒント | 意味 |
|:-----|:--------|
| `readOnlyHint` | この呼び出しでは変更内容は永続化されません。 |
| `destructiveHint` | この呼び出しではファイル、プロファイル、履歴が上書きまたは削除される可能性があります。 |
| `idempotentHint` | 同じ呼び出しを繰り返しても同じ結果になります。 |
| `openWorldHint` | この呼び出しはローカルマシンを超えて実行されます。 |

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

## エンジンおよび面接ツール

### `engine_catalog`

エンジンとボードを選択するための根拠を報告します。選択は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | 保存済みプロファイル。その場所によって、どのナショナルボードがこのプロファイルに対応可能かを決定する国と州が特定されます。 |
| `location` | string | `null` | プロファイルが存在する前に判断する場所で、例えば`"Sydney, Australia"`です。保存済みプロファイルの場所よりも優先されます。 |
| `country` | string | `null` | ISOコードまたは国名で、例えば`"GB"`です。`search.country`よりも優先されます。 |

`engines`（ボード、機能、インストール状態、プレフライトエラー）、`locale_boards`（各ナショナルボードにつき`serves_country`と`serves_place`を含む1行）、`native_readers`（国のシード数）、パスを渡した場合の`profile`、および`guidance`を返します。

`configure_engines`または`create_profile`の前にこれを呼び出してください。OpenRolesは`seeded_boards`を報告するため、アシスタントはユーザーに雇用主スラグを尋ねる必要がありません。

### `configure_engines`

セーブされたプロファイルにエンジンとボードの選択を適用します。アダプターのプレフライトチェックは、Sweepyがファイルを書き込む前に実行されます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | 必須 | 変更するセーブ済みプロファイル。 |
| `engines` | string array | `null` | 有効化するエンジンID。`sources.enabled`を置き換え、省略したエンジンは無効です。未設定のままにすると現在のリストを再利用します。 |
| `boards` | object | `null` | エンジンごとのボード選択、例: `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`。`"engine:board"` stringのリストでも構いません。 |
| `locale_sites` | string array | `null` | 有効化するナショナルボードID、例: `["reed"]`または`["ethical"]`。各IDはプロファイルの国に対応している必要があります。 |
| `sources_config` | object | `null` | 追加の`sources`設定を先にマージ、例: `{"keyed_api": {"providers": ["adzuna"]}}`。 |
| `dry_run` | boolean | `false` | プランを検証し、ファイルを書き込まずにその結果を報告します。 |

`profile_path`、`enabled_engines`、`boards_in_use`、`locale_boards`、`engines_not_enabled`、書き込まれた`sources`ブロック、および`dry_run`を返します。

### `profile_interview_questions`

ウィザードの質問を順序どおりに返すため、アシスタントがチャット内で同じ面接を実行できます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | 回答がすべてのデフォルトの初期値となるセーブ済みプロファイル。 |

`questions`を返し、それぞれに`id`、`label`、`writes_to`、`answer_type`、`hint`、`required`、`default`、`choices`が含まれます。Sweepyでは`name`、`titles`、`location`、`resume_path`のみが必要です。オプションの`zip`質問は郵便番号でエリアを絞り込みます。続く`radius`質問はその郵便番号または`location`内の都市から測定します。メトロスイープは都市単体でも動作します。米国外の郵便番号には、`python tools/fetch_geo_data.py --postal <CC>`を用いて一度構築した国テーブルが必要です。そのテーブルが欠けている場合、半径は都市にフォールバックします。

### `create_profile_from_interview`

質問IDでキー付けされた面接回答からプロファイルを構築します。このファイルはウィザードが保存する構造と同じです。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `answers` | object | 必須 | 回答対象の質問ID、例えば`{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`。 |
| `profile_path` | string | `null` | 更新対象の保存済みプロファイル。その回答は呼び出し元が省略したすべての質問を埋める。 |
| `output_filename` | string | `null` | カスタムYAMLパス。既存の保存済みプロファイルをデフォルトとし、新規なら`profiles/{name}_{title}.yaml`とする。 |

`profile_path`、`enabled_engines`、`engines_not_enabled`、`resume_tracks`、履歴書ドキュメント、およびポートフォリオ状態を返す。

## プロフィール作成およびスウィーピングツール

### `create_profile`

有効な各エンジンを検証した後、プロフィールファイルを作成する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `name` | 文字列 | 必須 | プロフィールに記載されるフルネーム。 |
| `titles` | string array | 必須 | 対象の職種名、例えば`["Paralegal", "Legal Assistant"]`。 |
| `location` | 文字列 | 必須 | 対象となる所在地（例：`"New York, NY"`）。 |
| `resume_path` | 文字列 | 必須 | PDFまたはDOCX形式の履歴書のパス。 |
| `resume_tracks` | オブジェクト配列 | `null` | 履歴書ごとに1つのエントリー。各エントリーには`name`およびオプションの`path`が含まれる。Sweepyは各投稿を対応するトラックに基づいて評価する。 |
| `portfolios` | オブジェクト配列 | `null` | ポートフォリオのエントリー。各エントリーには`track`、`url`、`path`、`pieces`がオプションで含まれる。 |
| `pieces_per_card` | 整数 | `3` | 各ポートフォリオエントリーの件数（1～10）。 |
| `remote_only` | ブール値 | `false` | 結果を100％リモートワークの職務に限定する。 |
| `include_hybrid` | ブール値 | `true` | ハイブリッドワークの職務も結果に含める。 |
| `min_salary` | 整数 | `0` | 年間最低基本給。0の場合、最低基本給は設定されていません。 |
| `must_have_skills` | 文字列配列 | `null` | マッチングを促進するスキル用語。 |
| `synonyms` | 配列の配列 | `null` | 代替可能な用語グループ（例：`[["docs-as-code", "documentation as code"]]`）。 |
| `boards` | object | `null` | エンジンごとのボード選択肢で、ウィザードのピッカーが返す形式、例えば`{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`。`"engine:board"`文字列のリストでも可。 |
| `engines` | string array | `null` | 有効化するエンジンID、例えば`["jobspy", "ats", "keyed_api"]`。`sources.enabled`に置き換わる。 |
| `locale_sites` | string array | `null` | 有効化する全国ボードID、例えば`["reed"]`。各IDはプロファイルの国に対応していなければならない。 |
| `custom_platforms` | オブジェクトの配列 | `null` | 追加ドメインで、各ドメインには `name` と `domain` があり、例えば `[{"name": "Dice", "domain": "dice.com"}]` のようになります。 |
| `platforms` | オブジェクト | `null` | プロフィールの`platforms`ブロックに統合されるプラットフォーム情報。 |
| `sources_config` | オブジェクト | `null` | エンジンの選択内容が`sources`ブロックに統合されました。すべてのエンジンは書き込み前に検証されます。 |
| `cache_config` | オブジェクト | `null` | キャッシュ設定（`enabled`および`ttl_seconds`）。 |
| `orchestrator_config` | オブジェクト | `null` | タイムアウトおよびサーキットブレーカー設定。 |
| `history_config` | オブジェクト | `null` | スウィーピング処理で除外される投稿を制御する設定。 |
| `job_tracking` | ブール値 | `true` | CSVにジョブ追跡用の列を追加し、以前の値も引き継ぐ。|
| `export_formats` | 文字列の配列 | `["pdf", "csv", "json"]` | `pdf`、`csv`、`json` の任意の組み合わせです。 |
| `output_dir` | 文字列 | `null` | スウィープのファイル用フォルダーです。デフォルトは `results` です。 |
| `timezone` | 文字列 | `null` | レポートファイル名の後ろに付ける時刻で、IANA 名または`±HH:MM` オフセットとして指定します。デフォルトはマシンのタイムゾーンです。 |
| `report_config` | オブジェクト | `null` | `style`、`cards_per_page`、`max_cards`、`max_postings` です。`0` を `max_cards` に指定すると無制限を意味します。 |
| `assessment` | 文字列 | `"agent"` | レポート制御機能。「`agent`」は、いずれかのカードにキーワードの重複がある場合にレポートの生成をブロックする。「`keyword`」はキーワードのみを含むレポートの生成を許可する。|
| `output_filename` | 文字列 | `null` | カスタムパス。「`profiles/{name}_{title}.yaml`」をデフォルト値とする。「Sweepy」は両方の部分を小文字に変換し、非英数字の文字をすべて「`_`」で置き換える。|

`orchestrator_config`は、`timeout_per_source_seconds`および`circuit_breaker`オブジェクトを受け取り、その中の`failure_threshold`と`cooldown_seconds`を処理します。

`history_config` は `enabled`、`retention_days`、`match`、`path` を受け取ります。`retention_days` はデフォルトで `4` となります。`match` は `url` または `url+role` を受け付け、`path` はデフォルトで `~/.sweepy/history.db` となります。

`portfolios` オンラインURL、ローカルPDF、Markdown、テキストファイル、またはファイルリストを受け取る。エントリに`track`を指定して各トラックごとに別のポートフォリオを保持し、選択したファイルを`submit_judgments`に`portfolio_highlight`として渡す。[`set_portfolio`](#set_portfolio)を使用して既存のプロフィールのポートフォリオを変更する。

`profile_path`、`enabled_engines`、`engines_not_enabled`、および新しいプロフィールの`resume_documents`を返す。各履歴書エントリは`path`とそれを使用するトラックを表示するが、解析されたテキストは含まない。

### `set_portfolio`

保存されたプロフィールが指定したポートフォリオを追加または置き換える。ユーザーがポートフォリオの名前を指定した後にこの処理を実行する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | 必須 | 既存のプロフィールファイル（YAML）へのパス。 |
| `portfolios` | オブジェクトの配列 | `null` | 追加するエントリー。`track`がないエントリーはすべてのトラックに適用されます。`replace`を空のリストとして渡すと、すべてのポートフォリオが削除されます。 |
| `replace` | ブール値 | `false` | 新しいポートフォリオを追加する前に、保存されているポートフォリオを削除します。`false` 新しいエントリーの名前が既存のエントリーと同じ場合は、その保存データを保持します。 |
| `pieces_per_card` | 整数 | `3` | カードごとにリストアップされるポートフォリオ作品の数（1～10）。未設定の場合は保存された値のまま保持。 |

`portfolios`、`pieces_per_card`、あるいはその両方を渡します。各エントリには、オプションの `track`、オプションの `url` または `path`、およびオプションの `{title, url, tags}` からなる `pieces` リストを指定します。

`profile_path`、`resume_tracks`、`portfolio_configured`、`portfolio_sources`、`portfolio_pieces_per_card`、`portfolio_guidance`を返します。プロフィールにポートフォリオがない場合は、`portfolio_guidance`でユーザーに何を尋ねるべきかが示されます。

### `run_sweep`

5段階のパイプラインを開始し、確定的なキーワードの重複スコアを返します。LLM（大規模言語モデル）の判断は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロファイルのパス YAML。省略された場合、Sweepyは最後に保存されたプロファイルを使用し、次に`profiles/`にある最新のプロファイルを使用し、その後ディスク上の最初の従来のプロファイル（`profiles/custom_profile.yaml`、`profiles/paralegal_nyc.yaml`、または`config.sample.yaml`）を使用する。 |
| `deduplicate` | ブール値 | `true` | この実行では、異なるボードから重複するURLやマッチする投稿を統合します。 |
| `include_seen` | ブール値 | `false` | 以前のスキャンで取得した投稿内容を表示し、その履歴を更新する。 |
| `include_dead` | ブール値 | `false` | 過去1日間で死亡と確認された投稿を再チェックします。 |
| `wait_seconds` | 整数 | `45` | コールが処理結果を返すまでの最長待機時間。値の範囲は0から600です。 |
| `timestamp` | string | `null` | レポートファイル名に使用されるユーザーのローカル時間。形式は`YYYY-MM-DD-HHMMSS`またはISO 8601です。アシスタントが会話から既に把握している時間を渡し、各レポートにはサーバーの時間ではなくユーザーの時間が表示されます。 |

ライブスキャンの実行時間はクライアントのタイムアウトよりも長くなることが多いため、パイプラインはバックグラウンドスレッドで処理を行います。`sweep_status: "running"`を返す呼び出しには`job_id`が含まれており、そのIDを`get_sweep_status`に渡します。状態が`completed`になるまでそのIDを使用します。

同じプロファイルとフラグを使用した2回目の呼び出しは、新たなジョブを開始するのではなく、実行中のジョブに追加されます。サーバープロセスは継続して実行されなければなりません。スウィーピー（Sweepy）のジョブIDはメモリ内に常に保持されており、再起動するとこれらのIDはクリアされます。

以下のいずれかのペイロードが返されます：

- 実行中：`sweep_status`、`job_id`、`progress`。`step`、`total`、`label`、`elapsed_seconds`、`debug_log`、`message`も含まれています。
- 完了済み：`sweep_status`、`job_id`、`discovered_count`、`new_count`、`previously_seen_count`、`active_count`、`top_match`、`top_roles`、`reports`、`job_ids`、`card_count`、`assessed_count`、`assessment_mode`、`assessment_required`、`skipped_sources`、`elapsed_seconds`、`debug_log`、および`message`。`top_roles`には最初の5つの役割が含まれています。
- 失敗: `status: "error"`, `message`, `job_id`, および `sweep_status: "failed"`。

`job_id` が開始したスウィープの進捗状況を待機します。

発見された投稿がすべて重複している場合、`previously_seen_count`は合計数を報告し、`active_count`は0を報告します。`include_seen`を`true`に設定した上で`run_sweep`を呼び出してこれらの投稿を確認してください。

MCPスウィープはコマンドラインと同じアーティファクト名を書き出し、`results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf` およびそれに対応する`.csv` と`.json` ファイルの場合と同様に`mcp` マーカーを追加します。CLIまたはウィザード実行ではマーカーなしの名前を書き出すため、フォルダー内でどのパスから各レポートが生成されたかが分かります。ユーザー自身の日時でファイルにスタンプを押すには`timestamp` を渡してください。これを渡さない場合、Sweepyはプロファイルの`export.timezone` から時刻を読み取ります。

ウィザード、CLI、および`run_sweep`はすべて`run_sweep_pipeline`を呼び出すため、1つのランク付けリストから同じファイルを書き出します。PDFは`report_limit`で上限が設定され、1ページ目に総数を記載します。CSVおよびJSONはすべてのロールを同じ順序で保持します。一致項目がないスウィープでも、要求された各形式のファイルは引き続き書き出されます。

### `get_sweep_status`

`run_sweep`によって開始された処理が完了するのを待ち、その進捗状況を報告する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep` からスウィープ処理のIDを取得する。デフォルトでは最新のジョブが使用される。 |
| `wait_seconds` | 整数 | `45` | コールが処理結果を返すまでの最長待機時間。値の範囲は0から600です。 |

各レスポンスは、対応する`run_sweep`の結果と同じフィールドを返します。`job_id`が欠落している場合や未知の場合は、`run_sweep`を参照するエラーが返されます。

完了したスウィープ処理では、そのカードもライブセッションに読み込まれるため、`get_jobs`、`submit_judgments`、`render_report`は「`completed`」という状態になった時点で動作します。

### `get_jobs`

現在のセッションに保存されているカード記録を、キーワードの重複度または提出されたマッチスコアに基づいてランク付けして返します。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むために使用されるプロファイル識別子。例：`pedro_writer`。 |
| `results_dir` | 文字列 | `"results"` | `report_session.json` を含むフォルダー。 |
| `limit` | 整数 | `null` | 返却するカードの数。0を指定するとすべてのカードが返される。Sweepyでは最低1枚の返却が必須となっている。 |
| `needs_description` | ブール値 | `null` | `true`は投稿内容のないカードのみを返します。`false`は投稿内容のあるカードのみを返します。 |

アクティブなプロフィールの`count`、`session_count`、`needs_description_count`、`jobs`、および履歴書（resume）データを返します。スキャン処理が実行中には、ペイロード（payload）に`sweep_status`、`running_job_id`、`progress`、そしてそのスキャン処理以前のカード情報を警告する`message`が追加されます。

#### 経歴書（Resume documents）

`resume_documents`は各レジュメファイルにつき1件のエントリを列挙する。各エントリは`path`、そのファイルを使用する`tracks`、および`text`である解析済みドキュメントを報告する。同じファイルを共有するものは1件のエントリとして追跡されるため、Sweepyはテキストを重複させない。ペイロードはさらに`resume_default_path`、`resume_configured`、`resume_guidance`を報告する。

アシスタントがそのテキストを判定する。プロフィールの`must_have_skills`および`synonyms`は決定的なキーワードパスのみを駆動する。これらからのスコアリングは候補者ではなくYAMLを測定する。

アシスタントは、採用担当者がファイルを読む方法そのままでファイルを解析します。転職可能なスキル、経験年数、専門分野、使用するツール、および各項目の内容を考慮してスコアを算出します。その後、求人広告に使用されている応募者管理システム（ATS: Applicant Tracking System）の解析方法に従ってファイルにスコアを付けます。

- 標準的な`Experience`または`Skills`セクションに記載されている用語は、証拠として扱われます。
- 表、ヘッダー、フッター、画像、または2列のサイドバー内にある同じ用語は評価対象外となります。
- アプライリンクがATSファミリーを明らかにした場合、アシスタントはそれを示します。例えばWorkday、Greenhouse、Lever、Ashby、iCIMS、Taleo、Workable、またはSmartRecruitersです。
- パーサーが認識できない情報は`concerns`に記載されます。

ファイルが欠落している場合や読み取れない場合、`text`の値は空のままとなりますが、エラーは表示されません。ファイルのパス自体は表示されるため、アシスタントは問題を報告できます。

### `submit_judgments`

アシスタントの評価結果は1つのカードにまとめられるか、一括で処理されます。nullでないフィールドのみが変更されます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep`または`get_jobs`から取得した安定したカードID。`judgments`を指定しない限り必須です。 |
| `match_pct` | 整数 | `null` | 0から100までのマッチ率。まず`resume_documents`を参照し、その後求人広告のATSの解析方法に従ってファイルにスコアを付けます。この値を指定するとカードのラベルが`MATCH`に変更されます。 |
| `resume_track` | 文字列 | `null` | カードに表示される履歴書のトラック（追跡情報）。 |
| `resume_color` | 文字列 | `null` | そのトラックに関連するバッジの色。 |
| `domain` | 文字列 | `null` | カードに表示される役割の専門分野。 |
| `summary` | 文字列 | `null` | カードの要約テキスト。 |
| `requirements` | 文字列 | `null` | 経歴書の内容と役割の関連性を示す説明文。 |
| `alignment` | 文字列 | `null` | 候補者に不利となる要素。満たされていない要件、経験年数のギャップ、専門分野の不一致、現場での期待との差異、給与が最低基準を下回る点など。 |
| `concerns` | 文字列 | `null` | 候補者に不利な点：満たされていない要件、経験年数のギャップ、専門分野の不一致、現場での期待との差異、基本給以下の給与、またはパーサーが処理できないデータなど。 |
| `has_extended_response` | 文字列 | `null` | 応募フォーマット（ポータルやメールなど）。 |
| `app_format` | 文字列 | `null` | 給与に関する情報。 |
| `comp` | 文字列 | `null` | 福利に関する情報。 |
| `benefits` | 文字列 | `null` | カードのテーマ設定。 |
| `page_theme` | 文字列 | `null` | カードテーマのオーバーライド。 |
| `portfolio_fit` | 整数 | `null` | 0から100のポートフォリオスコア。このカードでは`PORTFOLIO FIT`として表示される。 |
| `portfolio_highlight` | 文字列 | `null` | このアプリケーションで送信する情報の名称です。この項目がないカードは、プロフィールに保存されている情報を表示します。|
| `description` | 文字列 | `null` | スウィーピー（Sweepy）が解析できなかったカードのURLから読み取られた投稿内容です。|
| `judgments` | 配列 | `null` | 判断対象となるオブジェクトの一覧で、各オブジェクトには`job_id`およびそれに続く任意のフィールドが含まれます。これを`job_id`と組み合わせてはいけません。|

プロフィールではなく、ドキュメント自体を評価してスコアを付けます。`get_jobs`は解析された履歴書のテキストを`resume_documents`として返し、`must_have_skills`および`synonyms`は解析処理の結果のみを提供します。サイドバーのグラフィック内に表示されるスキルセットなど、解析エンジンが見落とす可能性のある情報も`concerns`に記録します。

統合されたカードデータを`job`として返します。一括処理の場合は`applied`、`jobs`、`rejected`のすべてが返されます。`rejected`ではセッション内に存在しないエントリーのIDが示されます。

### `import_jobs`

独立した調査で発見・検証された役割情報を追加します。スウィーピーはデフォルトでこれらの情報を確認しません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `jobs_json` | 文字列 | 必須 | JSON カードデータの配列。|
| `validate` | ブール値 | `false` | インポート前に各URLをリンクチェッカーで確認します。|

`imported`および`skipped`の両方を返します。レート制限やボット防止のための応答は未確認として扱われ、そのため投稿が無効であることを証明しません。

### `render_report`

現在のセッションからカードデータをPDF形式で出力します。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むために使用されるプロファイル識別子。 |
| `results_dir` | 文字列 | `"results"` | デフォルト出力用および保存されたセッション用のフォルダ名。|
| `output_filename` | 文字列 | `null` | PDFファイルのパス。ワークスペース内に存在する必要があります。空の値の場合、`{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf`に「」が書き込まれ、`results_dir`にもその名前が反映されます。この名前はコマンドラインで指定された日付と一致し、`mcp`マーカーも追加されます。|
| `playbook` | 文字列 | `""` | プレインテキスト形式の戦略メモです。スウィーピーは`&`および角括弧をエスケープ処理し、`**bold**`を太字で表示します。改行はそのまま保持されます。スウィーピーはテキストをセッションと共に保存するため、後で同じ処理を再度実行する際には保存されたテキストが再利用されます。保存されたテキストがない場合は空の値が使用されます。|
| `timestamp` | 文字列 | `null` | デフォルトファイル名のためのユーザーのローカル時間（`YYYY-MM-DD-HHMMSS`またはISO 8601形式）。`output_filename`が空の場合のみ適用されます。|

`pdf_report`、`pages`、`card_count`、`pdf_cards`、`pdf_limit`、`playbook_saved`を返す。`card_count`はセッション内のすべてのカードを数える。`pdf_cards`はPDFが印刷したカード数を数え、`pdf_limit`は`report_limit`からのバウンドを報告する。

プロフィールのデフォルト設定では`report.assessment: "agent"`が有効であり、キーワードの重複がある場合はレンダリングがブロックされます。エラーリストには`unassessed_job_ids`および`unassessed_titles`が記載されるため、アシスタントはどのように評価すべきかを把握できます。`report.assessment: "keyword"`を設定して混合されたレポートを許可するか、`SWEEPY_REQUIRE_JUDGMENTS=1`を使用してすべてのプロフィールに適用するかを選択できます。または`export_report`を設定して特定の条件を適用することもできます。

## 結果および履歴管理ツール

### `get_results`

ディスクから最新のスウィーピー処理結果を読み取ります。再処理や再評価は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 結果ファイルをフィルタリングするプロファイル識別子。これを省略すると、最新の結果ファイルが読み取られる。|
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されているフォルダー。|
| `limit` | 整数 | `10` | 返すトップロールの数。範囲は1から100まで。|

`result_file`、`pdf_report`、`csv_report`、`total_roles`、`top_roles`を返す。各ロールには`title`、`company`、`location`、`match_score`、`match_kind`、`resume_track`、`domain`、`url`、`playbook`が含まれる。

「`KEYWORD OVERLAP`」とラベル付けされたスコアは、最初の処理で得られた確定的な値です。マッチとして表示する前に`get_jobs`および`submit_judgments`を使用します。

### `export_report`

既存のスウィープデータからレポートファイルを再構築する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `json_source` | 文字列 | `null` | スウィープ処理の実行パス（JSON）。これは`profile_stem`よりも優先される。|
| `profile_stem` | 文字列 | `null` | 最新のマッチを見つけるために使用されるプロファイル識別子（JSON）。|
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されているフォルダー。|
| `formats` | 文字列配列 | `["pdf"]` | 出力形式：`pdf`、`png`、`csv`、または`json`。|
| `candidate_name` | 文字列 | `"Job Seeker"` | PDFヘッダー内の名前。|
| `output_dir` | 文字列 | `null` | 出力フォルダー。デフォルトではソースファイル（JSON）が保存されているフォルダーが使用される。|
| `job_tracking` | ブール値 | `null` | CSVエクスポートにジョブ追跡用の列を追加するかどうか。設定しない場合は、プロファイルの`export.tracking`設定に従う。|

`source_file`、`roles_exported`、`pdf_cards`、`pdf_limit`、`generated`、`errors`を返す。`generated`オブジェクトは、リクエストにこれらの形式が含まれる場合に`pdf`、`pdf_pages`、`png`、`csv`、`csv_rows`、`json`を保持する。`pdf_cards`はPDFが印刷したカード数を数え、`pdf_limit`は`report_limit`からのバウンドを名指す。PNGリクエストではPDFを先にレンダリングする。JSON出力は`{stem}_export.json`を書き込むため、それを供給するスウィープファイルを決して上書きしない。このツールは`profiles/<stem>.yaml`を読み取る。PDFはスウィープのマスヘッド、ポートフォリオルーティング、および上限を繰り返す。上限付きPDFは1ページ目に自身の制限を記載し、CSVは各行をすべて保持する。

### `clear_history`

報告された投稿内容を破棄し、次のスウィープ処理で再度報告できるようにする。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロファイル（YAML）のパス。|
| `profile_stem` | 文字列 | `null` | プロファイル識別子（例：`pedro_writer`）。|

`scope`、`cleared`、`remaining`を返す。履歴データはプロファイルごとに管理される。スウィープ処理後に両方のパラメータを指定しない場合、使用されたプロファイルの情報がクリアされる。この場合は`profile_path`または`profile_stem`を指定する必要がある。

## ドキュメント変換ツール

### `convert_document`

`.docx`、`.doc`、`.txt`、`.md`、`.pdf`をPDF形式に変換します。PDFソースファイルはそのまま変更されずに処理されます。レガシーな`.doc`ファイルにはMicrosoft Wordが必要です。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `document_path` | 文字列 | 必須 | 変換対象のファイルのパス。 |
| `pdf_path` | 文字列 | `null` | 出力先のパス。デフォルトはソースフォルダ。 |

`pdf_path` および `source_path` を返す。

### `convert_docx`

`python-docx` と `reportlab` を使用して DOCX 形式の履歴書を PDF に変換する。Microsoft Word が利用可能な場合は `docx2pdf` を使用する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `docx_path` | 文字列 | 必須 | `.docx` ファイルのパス。 |
| `pdf_path` | 文字列 | `null` | 出力先のパス。デフォルトは DOCX フォルダ。 |

`pdf_path` を返す。

## パスの指定方法

出力結果は必ず Sweepy フォルダ内に保存される。Sweepy フォルダ外に出力するには `SWEEPY_ALLOW_EXTERNAL_WRITES` を `1` に設定する必要がある。処理で開くことができる任意のパスを指定できる。
